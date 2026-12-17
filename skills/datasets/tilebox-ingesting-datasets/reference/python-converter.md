# Python Converter

Use `tilebox-python`'s semantic Assets API as the default converter implementation. The converter authors complete semantic assets with absolute location paths/URIs and metadata; `AssetCollection` validates them and compiles the `Assets`, `Storage`, and `Authentication` fields.

## Author Semantic Assets

Use:

- plain URI strings (`"tbx://<slug>/<path>"`, `"https://..."`, `"s3://..."`) directly on `Asset.primary` and `Asset.alternates` whenever no STAC `storage_schemes`, `authentication_schemes`, or `alternate_name` metadata is needed (`asset.href` returns the primary URL string);
- `AssetLocation`: an absolute href plus applicable Storage and Authentication schemes (or `alternate_name`) for external locations that need STAC registry metadata;
- `Band`: semantic common, EO, Raster, Classification, and SAR metadata;
- `Asset`: key, primary/alternate locations, media type (`MediaType` or MIME string), roles, Bands, and Asset-scoped metadata; and
- `AssetCollection`: one Item's validated mapping of asset keys to semantic Assets.

For user-owned files in a Tilebox storage location, pass a `"tbx://<slug>/<path>"` URI string directly (requires no `Storage` or `Authentication` registry entries):

```python
from tilebox.datasets.assets import Asset, MediaType

asset = Asset(
    key="mosaic",
    primary="tbx://outputs/runs/2026-12/scene.tif",
    media_type=MediaType.CLOUD_OPTIMIZED_GEOTIFF,
    roles=frozenset({"data"}),
)
```

For external cloud/STAC sources with alternates and registries:

```python
from tilebox.datasets.assets import Asset, AssetCollection, AssetLocation, Band

asset = Asset(
    key=asset_key,
    primary=AssetLocation(
        href=primary_href,
        storage_schemes=storage_schemes,
        authentication_schemes=authentication_schemes,
    ),
    alternates={
        "s3": AssetLocation(
            href=s3_href,
            alternate_name="S3",
            storage_schemes=storage_schemes,
        )
    },
    media_type=media_type,
    roles=roles,
    bands=(
        Band(
            name=band_name,
            data_type=data_type,
            nodata=nodata,
            eo=eo_properties,
            raster=raster_properties,
        ),
    ),
    projection=projection,
)
```

Use current generated protobuf constructors for typed EO, Raster, Projection, SAR, Classification, Storage, and Authentication values. Making an href absolute is path normalization, not a network request.

## Pass Semantic Assets Directly Or Compile Fields

`collection.ingest(...)` accepts `list[Asset]` or `AssetCollection` directly under `"assets"` (across record, columnar, DataFrame, and xarray inputs) and automatically populates sibling `storage` and `authentication` columns when external schemes are used:

```python
point = {
    "time": acquisition_time,
    "geometry": geometry,
    "stac_id": source_id,
    "cloud_cover": cloud_cover,
    "links": links_message,
    "assets": semantic_assets,  # list[Asset] or AssetCollection
}
```

Use `AssetCollection.from_assets(semantic_assets).to_fields(...)` when Links or another field references schemes not used by Assets, or when targeting approved nonstandard column names via `fields=`:

```python
asset_fields = AssetCollection.from_assets(semantic_assets).to_fields(
    storage=link_only_storage,
    authentication=link_only_authentication,
)
point = {"time": acquisition_time, "geometry": geometry, **asset_fields}
```

## What AssetCollection Owns

`AssetCollection` owns validation of asset keys, locations, roles, media types, registries, and Bands; STAC Asset-to-Band inheritance; registry merging; and deterministic wire compilation. Do not recreate generated Asset/registry messages by hand, compute href prefixes, or copy private SDK internals.

The converter still owns source normalization: merging valid legacy `eo:bands` and `raster:bands` into semantic Bands, converting relative href paths to absolute hrefs without requesting every object, choosing roles and alternates, and applying approved lossless cloud-native alternates (such as exact AWS virtual-hosted REST endpoints `https://{bucket}.s3.amazonaws.com/{key}` → `s3://{bucket}/{key}` after validating the hostname and rejecting query-bearing, website, CDN, or access-point URLs).

## Keep Datapoints Flat And Encode Enums As Public Strings

Pass a flat mapping from dataset field names to scalar values, geometries, semantic Assets, or generated protobuf messages (never a nested `properties` dict). Repeated message fields are lists of message instances.

For `"type": "enum"` fields, supply exact public strings (or `list[str]` for repeated enums) — never protobuf numbers, generated symbols, or legacy enum constants. Omit missing scalars; omitted and empty lists are equivalent for repeated enums and deduplicated in first-occurrence order by the backend. See [Enum fields rules](../../tilebox-datasets/SKILL.md#enum-fields-rules).

## Ingest By Collection And Validate Round-Trips

Group converted points by target collection and use `allow_existing=True` for idempotent retries of identical payloads (changed records follow the recipe's revision policy):

```python
ids = collection.ingest(points_for_collection, allow_existing=True, show_progress=True)
```

Round-trip queried scalar datapoints (`iter_datapoints(data)` or `data.isel(time=0)`) through `AssetCollection.from_datapoint(datapoint)` (which automatically unwraps `LazyMessage` cells) and assert semantic equality rather than internal binary encoding. Test three layers separately: source → semantic `Asset`/`Band`, semantic round-trip via `to_fields()` / `from_datapoint()`, and live ingestion + query-back.
