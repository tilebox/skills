# Geospatial IO: COGs, Zarr, And Cloud-Native Rasters

## Default Format Choices

- **Final 2D raster / RGB / single-scene or mosaic product:** Cloud Optimized GeoTIFF (**COG**).
- **Distributed workflow intermediate / multidimensional datacube / dense ML embeddings:** **Zarr v3**.
- **Vector / tabular geospatial output:** GeoParquet.
- **Quicklook / thumbnail / static preview:** PNG.
- **Legacy scientific interoperability only:** NetCDF (avoid as a distributed partial-write rendezvous).

Preserve essential encoding metadata on every output: CRS, affine transform, dtype, nodata/mask, scale/offset, units, band/variable names, dimension names, and chunking. Never change dtype or integer packing without updating scale/offset, and never mix incompatible dtypes/nodata in one raster.

## Reading COGs With `tilebox-storage` And `async-geotiff`

Use `context.aio.storage.assets.open_geotiff(asset)` (for dataset assets) or `context.aio.storage.open_geotiff("tbx://<slug>/<path>")` / `context.aio.storage[location].open_geotiff(path)` (for saved storage locations) with `window_from_bounds` for bounded HTTP/object-storage range reads.

- **Read once per asset:** When the AOI window and temporaries fit memory, open each asset once and read the entire required window in one call. Never loop over small output blocks reading the same remote asset repeatedly; `async-geotiff` handles internal COG tiles and range coalescing.
- **Bounds & CRS:** Bounds are `(west, south, east, north)`. Pass the CRS of those bounds to `window_from_bounds(..., crs=...)`.
- **No implicit math:** `geotiff.read(window=...)` returns raw stored values; apply `asset.raster.scale` / `offset`, masks, alignment, and reprojection explicitly.
- **Fall back to full download** only when a file is not cloud-optimized, lacks HTTP byte-range support, requires a local path for GDAL/non-COG formats (JP2/HDF/NetCDF/GRIB), or most bytes are needed.

### Sentinel-2 L2A COG + SCL Alignment Pattern

RGB bands are 10 m while SCL is 20 m. Read them concurrently via `context.aio.storage.assets`, apply per-asset scale/offset, and reproject SCL onto the RGB pixel grid with nearest-neighbor resampling:

```python
import asyncio
import numpy as np
from rasterio.enums import Resampling
from rasterio.warp import reproject
from tilebox.datasets.assets import AssetCollection
from tilebox.storage.geotiff import window_from_bounds

assets = AssetCollection.from_datapoint(datapoint)  # single scalar datapoint
rgb_assets = [assets["red"], assets["green"], assets["blue"]]
scl_asset = assets["scl"]
storage = context.aio.storage

rgb_tiffs, scl_tiff = await asyncio.gather(
    asyncio.gather(*(storage.assets.open_geotiff(a) for a in rgb_assets)),
    storage.assets.open_geotiff(scl_asset),
)
ref = rgb_tiffs[0]
if any((t.crs, t.transform, t.width, t.height) != (ref.crs, ref.transform, ref.width, ref.height) for t in rgb_tiffs[1:]):
    raise ValueError("RGB assets must share a pixel grid")

rgb_win = window_from_bounds(ref, bounds=bounds, crs="EPSG:4326", require_fully_contained=True)
scl_win = window_from_bounds(scl_tiff, bounds=bounds, crs="EPSG:4326", require_fully_contained=True)
rgb_chunks, scl_chunk = await asyncio.gather(
    asyncio.gather(*(t.read(window=rgb_win) for t in rgb_tiffs)),
    scl_tiff.read(window=scl_win),
)

channels = []
for asset, chunk in zip(rgb_assets, rgb_chunks, strict=True):
    r = asset.raster
    scale = r.scale if r and r.scale is not None else 1.0
    offset = r.offset if r and r.offset is not None else 0.0
    channels.append(chunk.data[0].astype(np.float32) * scale + offset)
rgb = np.stack(channels, axis=-1)

scl_on_rgb = np.zeros(rgb.shape[:2], dtype=scl_chunk.data[0].dtype)
reproject(
    source=scl_chunk.data[0],
    destination=scl_on_rgb,
    src_transform=scl_chunk.transform,
    src_crs=scl_tiff.crs,
    dst_transform=rgb_chunks[0].transform,
    dst_crs=ref.crs,
    resampling=Resampling.nearest,
    src_nodata=0,
    dst_nodata=0,
)
valid = np.isin(scl_on_rgb, [2, 4, 5, 6, 11])  # tune classes for the application
masked_rgb = np.where(valid[..., None], rgb, np.nan)
```

## Writing Valid COGs

`async-geotiff` is read-only. Write COGs with a COG-aware writer — prefer `odc.geo.cog.write_cog` when already working with `odc.geo` / `xarray` (`write_cog(da, ":mem:")` avoids temp files when output bytes fit memory), or the GDAL `COG` driver / `rio-cogeo`. Never label a plain tiled GeoTIFF a COG.

- **Tiles & compression:** 256 or 512 internal tiles; `ZSTD` or `DEFLATE` with `predictor=2` for integer rasters and `predictor=3` for float rasters; JPEG/WebP only for lossy visualization (never pair lossy compression with nodata sentinels — use an internal mask/alpha instead).
- **Overview resampling:** `nearest` or `mode` for categorical/QA/class rasters; `average` or `bilinear` for continuous values and stretched RGB.
- **Web-optimized COGs:** Only use `GoogleMapsCompatible` / `--web-optimized` when direct web-map tile serving is an explicit requirement.
- **Validation:** Run `rio cogeo validate output.tif` when developing or changing writer settings or inspecting an unfamiliar input — do not run a validator inside every production task.

## Zarr v3 For Cubes And Distributed Intermediates

Compose Zarr directly over `obstore` using `zarr.storage.ObjectStore` backed by `context.cache.open_store()` (for job-scoped intermediates) or `context.storage.open_obstore("tbx://<slug>", write=True)` / `context.storage[slug].open_obstore(write=True)` (for durable outputs):

```python
import xarray as xr
import zarr

store = zarr.storage.ObjectStore(await context.aio.cache.open_store())

# 1. Setup task creates schema once before fanout:
root = zarr.open_group(store, path="cube.zarr", mode="w")
arr = root.create_array(
    "mosaic",
    shape=(bands, ny, nx),
    chunks=(bands, 512, 512),
    dimension_names=("band", "y", "x"),
    dtype="float32",
    fill_value=np.nan,
)

# 2. Worker tasks write deterministic, non-overlapping regions:
group = zarr.open_group(store, path="cube.zarr", mode="a")
group["mosaic"][:, y0:y1, x0:x1] = chunk_data

# 3. Downstream labeled reads subset BEFORE .load():
cube = xr.open_zarr(store, group="cube.zarr", consolidated=False)
patch = cube["mosaic"].isel(y=slice(y0, y1), x=slice(x0, x1)).load().to_numpy()
```

- Initialize schema, dimensions, chunks, dtype, fill values, compressors, and CRS/grid attributes once in a setup stage; never let concurrent workers race to create arrays.
- Align storage chunks to common worker write/read regions; avoid overlapping concurrent writes, tiny chunks, or scene-sized chunks.
- Use direct `zarr` writes for concurrent region updates; use `xarray` for bounded labeled reads (always subset before `.load()` / `.to_numpy()`).

### Georeferencing With GeoZarr (`zarr-cm`)

Write Zarr v3 CRS and grid metadata with `zarr-cm` (`proj` + `spatial` conventions) mapped directly from `odc.geo.geobox.GeoBox` instead of ad-hoc `crs`/`transform` attributes or `geozarr-toolkit` (whose published PyPI release emits 404 draft `v1` schema URLs and colon-suffixed names). GeoZarr is still evolving, so keep `zarr-cm` as the source of truth for convention identifiers and schemas:

```python
from zarr_cm import insert_many, proj, spatial

epsg = target.crs.to_epsg()
root.attrs.update(
    insert_many(
        {"scale_factor": 0.0001},  # or use create_many({...}) with no custom attrs
        {
            "proj": proj.create(
                code=f"EPSG:{epsg}" if epsg is not None else None,
                wkt2=target.crs.to_wkt(),
            ),
            "spatial": spatial.create(
                dimensions=["y", "x"],
                transform=list(target.transform)[:6],
                bbox=list(target.boundingbox),
                shape=list(target.shape.yx),
            ),
        },
    )
)
```

- Match `spatial:dimensions` to each array's Zarr v3 `dimension_names` case-sensitively, in `[Y, X]` order. Do not pass `list(target.dims)` into `spatial:dimensions` unless you also pass `target.dims` to `dimension_names`, because `odc-geo` uses `("latitude", "longitude")` for geographic CRSs such as `EPSG:4326`.
- Pass `spatial:transform` in Rasterio/`Affine` order `[a, b, c, d, e, f]` (`list(target.transform)[:6]` or `list(geotiff.transform)[:6]`), not GDAL `GetGeoTransform` `[c, a, b, f, d, e]`.
- Declare `proj` and `spatial` once on the root group when all direct child arrays share one `GeoBox`; group inheritance covers direct child arrays only, not nested groups.
- GeoZarr does not require explicit 1D `y`/`x` coordinate arrays, and reader support is still catching up (`rioxarray` currently checks for pre-v0.1 `"proj:"`/`"spatial:"` names and misses v0.1 `zarr-cm` attributes). Write explicit 1D coordinate arrays only when downstream consumers need `xarray` `.sel(x=..., y=...)` or `rioxarray`.

### Multiscales Overview Pyramids

When a Zarr v3 output needs multi-resolution overviews, write `multiscales` with `zarr-cm` over direct child arrays (`"0"`, `"1"`, `"2"`) built from `target.zoom_out(2**level)` instead of `ndpyramid` (Zarr v2) or `eopf-geozarr` (heavy EOPF/Dask converter):

```python
from zarr_cm import create_many, multiscales, proj, spatial

layout = []
for level in range(3):
    gbox = target if level == 0 else target.zoom_out(2**level)
    root.create_array(
        str(level),
        shape=(bands, gbox.shape.y, gbox.shape.x),
        chunks=(1, 1024, 1024),
        dimension_names=("band", "y", "x"),
        dtype="uint16",
        fill_value=0,
    )
    entry = {
        "asset": str(level),
        "transform": {
            "scale": [1.0, 1.0] if level == 0 else [2.0, 2.0],
            "translation": [0.0, 0.0],
        },
        "spatial:transform": list(gbox.transform)[:6],
        "spatial:shape": list(gbox.shape.yx),
    }
    if level > 0:
        entry["derived_from"] = str(level - 1)
    layout.append(entry)

epsg = target.crs.to_epsg()
root.attrs.update(
    create_many(
        {
            "proj": proj.create(
                code=f"EPSG:{epsg}" if epsg is not None else None,
                wkt2=target.crs.to_wkt(),
            ),
            "spatial": spatial.create(
                dimensions=["y", "x"],
                bbox=list(target.boundingbox),
            ),
            "multiscales": multiscales.create(layout=layout, resampling_method="average"),
        }
    )
)
```

- Omit `spatial:transform` and `spatial:shape` from the root group when declaring `multiscales`; they move onto each `multiscales.layout` entry, leaving only `proj`, `spatial:dimensions`, `spatial:bbox`, and `multiscales` at root.
- Set `entry["transform"]` (`scale`, `translation`) relative to `derived_from` (`[2.0, 2.0]` and `[0.0, 0.0]` at every derived level in a chained power-of-2 pyramid with pixel-corner registration), while `entry["spatial:transform"]` and `entry["spatial:shape"]` carry that level's absolute values.
- Keep pyramid levels as direct child arrays so they inherit `proj` and `spatial:dimensions` from the root group; nested child groups must re-declare `proj` and `spatial`.
