---
name: tilebox-storage
description: "Accesses Tilebox storage locations and dataset assets with tilebox-storage and the tilebox storage-location CLI. Use when registering, testing, browsing, or watching BYO buckets or local storage locations (AWS S3, GCS, Azure Blob, Cloudflare R2, Tigris, S3-compatible, local); reading or writing object bytes; opening native obstore stores; streaming COG windows; composing Zarr v3 stores; or referencing user-owned assets with tbx:// links."
license: MIT
compatibility: Requires tilebox-storage and the tilebox CLI for storage-location management.
metadata:
  author: tilebox
---

# Tilebox Storage

Use this skill for object storage access via `tilebox-storage` and `tilebox storage-location`. Tilebox Storage is a control plane for credentials and location metadata; data bytes move directly between your process and cloud or local storage via `obstore` (never proxied through Tilebox).

## Two Python API Surfaces

`tilebox.storage.Client` (sync) and `tilebox.storage.aio.Client` (async) expose two distinct surfaces:

1. **Saved storage locations (top-level methods):** Read, write, and open native `obstore` stores for registered Tilebox storage locations by `(location, path)`.
2. **Dataset assets (`client.assets` sub-client):** Read-only access to `Asset` objects decoded with `AssetCollection.from_datapoint(...)` (supports `tbx://`, `s3://`, `gs://`, `az://`, `abfs://`, `https://`, and `file://`).

Inside workflow tasks, **use the runner-authenticated clients on `ExecutionContext`** (`context.storage` for sync tasks, `context.aio.storage` for async tasks) instead of constructing a new `Client()`. Outside workflows, instantiate `tilebox.storage.Client()` or `tilebox.storage.aio.Client()`; HTTP connection pools are shared automatically and clients do not need closing.

### Saved Storage Locations

```python
from pathlib import Path
from tilebox.storage import Client

storage = Client()  # or context.storage inside a sync Task

# Read and write by (slug_or_uuid, bucket_relative_path)
storage.write_bytes("outputs", "runs/2026-12/summary.json", b'{"ok": true}', content_type="application/json")
storage.upload("outputs", "runs/2026-12/mosaic.tif", Path("mosaic.tif"))
data = storage.read_bytes("outputs", "runs/2026-12/summary.json")
storage.download("outputs", "runs/2026-12/mosaic.tif", Path("local.tif"))

# Native obstore store with automatic delegated credential renewal
store = storage.open_obstore("outputs", write=True)

# Inspect locations and recent upload events
locations = storage.locations()
loc = storage.location("outputs")
events = storage.list_events("outputs", limit=10)
```

In async code (`tilebox.storage.aio.Client` or `context.aio.storage`), the same methods are `async` (`read_bytes`, `download`, `write_bytes`, `upload`, `open_obstore`, plus async `open_geotiff(location, path)`), while `iter_bytes(location, path)` returns an `AsyncIterator[bytes]` consumed with `async for`.

### Dataset Assets (`client.assets`)

```python
from tilebox.datasets.assets import AssetCollection
from tilebox.storage.geotiff import window_from_bounds

assets = AssetCollection.from_datapoint(datapoint)
storage = context.aio.storage  # or tilebox.storage.aio.Client()

resolved = await storage.assets.resolve(assets["red"])  # async on aio.Client!
raw = await storage.assets.read_bytes(assets["thumbnail"], max_bytes=2_000_000)
geotiff = await storage.assets.open_geotiff(assets["red"])
window = window_from_bounds(geotiff, bounds=(west, south, east, north), crs="EPSG:4326")
chunk = await geotiff.read(window=window)
```

Pass `AssetAccessPolicy(preferred_schemes=("s3", "https"))` at client construction only when location-scheme priority must be constrained. Locations without authentication metadata use unsigned cloud requests automatically; do not invent AWS or cloud credentials for public open-data assets. Microsoft Planetary Computer `signed_url` SAS tokens are fetched, container-cached, and refreshed automatically. For external private S3 catalogs outside Tilebox Storage, pass `s3_credentials={"<scheme_name>": provider}` at `Client(...)` construction.

## Sharp Contracts And Gotchas

- **`str` is always a slug; `UUID` is always an ID.** Passing a UUID-formatted string looks up a slug and fails. Convert UUID strings with `uuid.UUID(...)` when looking up by ID (such as `self.trigger.storage_location_id` in a `StorageEventTask`).
- **Whole-bucket paths.** `StorageLocation.default_prefix` only sets the starting folder when browsing in the Console. All SDK object keys remain relative to the bucket root.
- **Pair sync/async `obstore` calls with the store type.** Always pair stores from `tilebox.storage.aio.Client.open_obstore()` with async `obstore` functions (`get_async`, `put_async`, `head_async`, `list(...).collect_async()`) — calling sync `obstore` functions on an async store blocks credential renewal when temporary tokens expire.
- **`open_obstore(location, write=...)` permissions.** `write=None` (default) follows the location's configured access; `write=True` requires delegated writes (`allow_write=true` on the location); `write=False` requests read-only credentials for delegated modes. Read helpers request `write=False`. Static keys, `client_managed`, `anonymous`, and `local` permissions are not narrowed by the flag.
- **Credential renewal.** Delegated sessions (AWS STS role, GCS impersonation, Azure user-delegation SAS, R2 temporary credentials) renew automatically via `obstore` (30 min read, 15 min read-write) bound to the location UUID. Static credentials do not auto-refresh; reopen the store after key rotation. Never fall back to ambient cloud credentials.
- **Overwrite defaults:** `download()`, `write_bytes()`, and `upload()` overwrite by default (`overwrite=True`; `download` uses atomic replacement). Pass `overwrite=False` to raise `FileExistsError` / `AlreadyExistsError` when preserving existing targets.
- **COG reads do not transform pixels.** `open_geotiff` + `read(window=...)` returns raw stored values; apply `asset.raster.scale`/`offset`, nodata/masks, alignment, and reprojection explicitly.
- **Zarr v3 composes directly on `obstore`.** There is no `open_zarr()` wrapper. Pass the store from `open_obstore()` (or `resolved.store` from `storage.assets.resolve()`) straight into `zarr.storage.ObjectStore(store)` (or `context.cache.open_store()` for job-scoped intermediates). For georeferenced Zarr v3 outputs, write GeoZarr `proj`/`spatial`/`multiscales` metadata with `zarr-cm` (see `tilebox-workflow-authoring` → `reference/geospatial-io.md`).

## Referencing User-Owned Assets (`tbx://`)

For datasets pointing at files in a Tilebox storage location, pass a `"tbx://<slug>/<path>"` URI string directly to `Asset(primary=...)` (use `AssetLocation` only when attaching STAC `storage_schemes`, `authentication_schemes`, or `alternate_name`):

```python
from tilebox.datasets.assets import Asset, MediaType

asset = Asset(
    key="mosaic",
    primary="tbx://outputs/runs/2026-12/mosaic.tif",
    media_type=MediaType.CLOUD_OPTIMIZED_GEOTIFF,
    roles=frozenset({"data"}),
)
```

`tbx://` requires only the dataset's `Assets` column (no `Storage` or `Authentication` registry columns) and resolves through the caller's Tilebox storage permissions at read time.

## Manage Storage Locations With The CLI

Use `tilebox storage-location` (inspect exact flags with `tilebox agent-context storage-location <subcmd> --output-schema`):

```bash
tilebox storage-location list --json
tilebox storage-location get <slug> --json
tilebox storage-location ls <slug> runs/ --recursive --limit 50 --json  # prefix is positional; paginate with --page-token
tilebox storage-location test <slug> --json
tilebox storage-location watch <local-slug>   # emit local events while developing storage automations
tilebox storage-location events <slug> --json
```

Supported providers under `tilebox storage-location create`: `aws-s3`, `gcs`, `azure-blob`, `cloudflare-r2`, `tigris`, `s3-compatible`, and `local`.

- Prefer delegated access (`aws-s3` IAM role, `gcs` service account impersonation, `azure-blob` user-delegation SAS, `cloudflare-r2` delegation) over static keys when connecting cloud buckets.
- Always run `tilebox storage-location test <slug> --json` (or `test draft`) after connecting a bucket to verify cloud IAM and prefix access.
- Cloud upload push notifications currently support AWS S3 (SNS), GCS (Pub/Sub), and Azure Blob (Event Grid), plus `storage-location watch` for local folders (not yet R2, Tigris, or S3-compatible). Keep `tilebox storage-location session` output out of logs, commits, and chat because it prints live credentials.
- In Go (`tilebox-go/storage/v1/bucket`), use `bucket.OpenBucket(ctx, store, slug, bucket.WithReadAccess()/WithWriteAccess())` (or `OpenBucketByID` for UUIDs); `OpenBucket` intentionally rejects `local` locations — call `store.CreateAccessSession` and `os.OpenRoot(session.Local.Path)` instead.
- For provider-specific IAM trust policies or bucket setup steps, look up `tilebox docs search "storage connect <provider>"` or fetch `https://tilebox.com/docs/storage/llms.txt`.

## Output Storage And Legacy Clients

- Public open-data source access does not grant write/output storage. Local directories work for single-process quickstarts; remote or distributed workflows require a registered shared storage location (Tilebox-managed hosted buckets are not generally available yet, so use BYO cloud storage).
- Legacy provider clients (`CopernicusStorageClient`, `ASFStorageClient`, `USGSLandsatStorageClient`) exist only as a temporary exception for unmigrated open-data datasets (`open_data.copernicus.*`, `open_data.asf.*`, `open_data.usgs.*`) documented in `tilebox-datasets` → `reference/provider-access.md`. Never use them in new storage code.
