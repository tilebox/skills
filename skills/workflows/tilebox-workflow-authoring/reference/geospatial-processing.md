# Geospatial Processing: CRS, `odc.geo`, Masking, And EO Pitfalls

## Target Grids And Reprojection With `odc.geo`

Prefer `odc.geo` for CRS-aware geometry, target grids, and reprojection unless you need GDAL-specific formats/warping, curvilinear climate grids, or conservative area-weighted regridding (`xESMF`).

```python
import xarray as xr
from odc.geo.geobox import GeoBox
from odc.geo.xr import wrap_xr
from rasterio.enums import Resampling

src_grid = GeoBox(shape=arr.shape, affine=src_transform, crs=src_crs)
da = wrap_xr(xr.DataArray(arr, dims=("y", "x")), gbox=src_grid)
aligned = da.odc.reproject(how=target_grid, resampling=Resampling.nearest, dst_nodata=chosen_nodata)
```

Grid and projection rules that prevent subtle bugs:
- **Compute on aligned native grids first:** Avoid reprojection when selected scenes already share a pixel grid; reproject to `EPSG:3857` or another delivery CRS only at final publication. When sources do not align, snap one shared target `GeoBox` early (equal-area CRS for area-weighted statistics, local UTM/projected CRS for regional analysis) so all workers write identical pixel grids.
- **Axis order & units:** Always pass `always_xy=True` to `pyproj.Transformer.from_crs(...)`. Remember `EPSG:4326` is in degrees, not metres, and transform AOIs into the target CRS before computing pixel windows or buffers.
- **Explicit `dst_nodata`:** Choose `dst_nodata` compatible with the output dtype (never default to `0` blindly or pass float `NaN` into an integer array).
- **Resampling by pixel semantics:** Always use `Resampling.nearest` (or `mode` when downsampling) for categorical classes, QA bitfields, SCL, and validity masks. Reproject continuous bands separately from categorical masks.
- **Catch axis swaps early:** Prototype with a **non-square** AOI/grid (`height != width`) so row/column and `(band, y, x)` vs `(y, x, band)` mixups fail immediately instead of hiding.

## Masking, Nodata, And Quality Layers

- **Be explicit about mask polarity across APIs:** GDAL/Rasterio valid masks use nonzero/255 = valid; NumPy masked arrays use `True` = invalid; alpha bands denote display/validity.
- **Combine source masks and QA:** Apply both source nodata/read masks and product QA/SCL classes; inspect live metadata before assuming `0` is fill.
- **AOI-level validity over scene cloud cover:** Scene-level `cloud_cover` is only a coarse query prefilter (a 60% cloudy scene can be clear over a small AOI, and a 5% cloudy scene can have a cloud right over the target). Compute AOI-level validity from SCL or QA pixels.
- **Sentinel-2 grouping:** Group by exact `datatake_id` for single-pass acquisitions or by UTC acquisition day for daily composites — check the live dataset schema for the exact field.
- **Morphology on chunks:** If applying `scipy.ndimage` dilation/erosion to cloud masks across chunked workers, include a pixel halo and crop before writing.

## Time-Series Compositing And Visualization

- **Fixed stretch limits prevent flicker:** Derive consistent band mapping, gamma, colormap, and min/max stretch limits from a baseline, documented physical range, or sequence-wide robust percentiles and reuse them across every frame. Per-frame auto-stretching creates flicker and hides or fabricates real change.
- **Sort by acquisition metadata, not filenames.** Handle empty/partial periods explicitly (omit, hold, or mark nodata) rather than stretching missing data, and represent irregular acquisition timing honestly.
- **Video/animation formats:** Declare encoders in `pyproject.toml` (never assume system ffmpeg/codecs). Prefer MP4 for broad compatibility, WebM for web, GIF only for short low-color previews; fix frame dimensions and pixel format, and decode/verify the final artifact (not just intermediate PNGs).

## SAR And ML Processing Rules

- **SAR comparability:** For change detection, match relative orbit, pass direction, mode, polarization, and incidence geometry; regridding does not eliminate viewing-geometry differences. Never mix amplitude, power/intensity, linear, and dB domains accidentally (compute ratios, thresholds, and averaging in the intended domain). Remember `open_data.aws_earth.sentinel1` is GRD-only (no phase for InSAR). Flood/maritime masks need terrain/permanent-water/coast context to control shadow, layover, wind, and sidelobe false positives.
- **ML inference:** Validate band order, units, scale/offset, and normalization against model metadata; compute tile-center lat/lon/GSD/timestamps from the tile `GeoBox` (never mutable global state). Use fixed model-sized tiles with halos cropped before stitching, deterministic overlap deduplication for vector detections, and process-local `@lru_cache` lazy model loading (`dependencies.md`).
