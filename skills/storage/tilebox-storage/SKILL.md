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

1. **Saved storage locations (top-level URI methods & location handles):** Read, write, and open native `obstore` stores by `"tbx://<slug>/<path>"` URI (or `"tbx://<slug>[/<prefix>]"` for `open_obstore`), or bind a location/prefix handle with `storage[location]` and `.dir(prefix)`.
2. **Dataset assets (`client.assets` sub-client):** Read-only access to `Asset` objects decoded with `AssetCollection.from_datapoint(...)` (supports `tbx://`, `s3://`, `gs://`, `az://`, `abfs://`, `https://`, and `file://`).

Inside workflow tasks, **use the runner-authenticated clients on `ExecutionContext`** (`context.storage` for sync tasks, `context.aio.storage` for async tasks) instead of constructing a new `Client()`. Outside workflows, instantiate `tilebox.storage.Client()` or `tilebox.storage.aio.Client()`; HTTP connection pools are shared automatically and clients do not need closing.

### Saved Storage Locations

```python
from pathlib import Path
from tilebox.storage import Client, parse_tbx_uri, tbx_uri

storage = Client()  # or context.storage inside a sync Task

# Top-level methods take tbx://<slug>/<path> URIs; writes return the canonical tbx:// URI
summary_uri = storage.write_bytes("tbx://outputs/runs/2026-12/summary.json", b'{"ok": true}', content_type="application/json")
mosaic_uri = storage.upload("tbx://outputs/runs/2026-12/mosaic.tif", Path("mosaic.tif"))
data = storage.read_bytes(summary_uri)
storage.download(mosaic_uri, Path("local.tif"))

# Or bind a location handle by slug or UUID (with lazy .dir(...) prefix views)
run_dir = storage["outputs"].dir("runs/2026-12")
run_dir.write_bytes("metrics.json", b'{"count": 4}', content_type="application/json")
metrics_uri = run_dir.uri("metrics.json")  # "tbx://outputs/runs/2026-12/metrics.json"

# Native obstore store with automatic delegated credential renewal (optional prefix scope)
store = storage.open_obstore("tbx://outputs/runs/2026-12", write=True)  # or run_dir.open_obstore(write=True)

# Inspect locations and recent upload events (metadata methods take bare slugs / UUIDs)
locations = storage.list_locations()
loc = storage.get_location_info("outputs")
events = storage.list_events("outputs", limit=10)
```

In async code (`tilebox.storage.aio.Client` or `context.aio.storage`), top-level and `storage[location]` (`AsyncLocationStorage`) I/O methods are `async` (`read_bytes`, `download`, `write_bytes`, `upload`, `open_obstore`, plus async `open_geotiff(uri)` / `.open_geotiff(path)`), while `iter_bytes(uri)` / `.iter_bytes(path)` returns an `AsyncIterator[bytes]` consumed with `async for`. `.dir(path)` and `.uri(path)` stay synchronous.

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

- **`tbx://` URIs vs bare slugs and UUIDs.** Top-level object methods take `"tbx://<slug>/<path>"` (`open_obstore` also accepts `"tbx://<slug>"` or `"tbx://<slug>/<prefix>"`). Location handles (`storage[slug_or_uuid]`) and `get_location_info(slug_or_uuid)` accept a slug `str` or `UUID` — passing a UUID-formatted `str` looks up a slug and fails, so convert UUID strings with `uuid.UUID(...)` (or index `context.storage[self.trigger.storage_location_id]` directly in a `StorageEventTask`). `list_events(slug)` and `tbx_uri(slug, path)` require a bare slug.
- **Never pass `tbx://` URIs to `Path` or `PurePosixPath`.** `PurePosixPath("tbx://slug/a/b")` collapses `//` to `tbx:/slug/a/b`. Use `parse_tbx_uri(uri)` (`-> (slug, PurePosixPath)`) and `tbx_uri(slug, path)`. Strict validation rejects empty segments (`//`), backslashes (`\`), leading or trailing `/`, `.`, `..`, `?`, `#`, and control characters.
- **Whole-bucket paths and `.dir()` scoping.** `StorageLocation.default_prefix` only sets the starting folder when browsing in the Console; bucket paths stay relative to the bucket root unless scoped with `.dir(prefix)` or `"tbx://<slug>/<prefix>"`. `.dir()` accepts relative directory paths only (rejects `tbx://` URIs); read/write/`uri()` on a handle accept either a relative path or a matching `tbx://` URI strictly inside its prefix. On an `AsyncLocationStorage` created from a `UUID`, `.uri()` is sync and raises `ValueError` until `get_location_info`, `list_locations`, or a write has cached the `UUID -> slug` mapping.
- **Pair sync/async `obstore` calls with the store type.** Always pair stores from `tilebox.storage.aio.Client.open_obstore()` with async `obstore` functions (`get_async`, `put_async`, `head_async`, `list(...).collect_async()`) — calling sync `obstore` functions on an async store blocks credential renewal when temporary tokens expire.
- **`open_obstore(uri, write=...)` permissions and reuse.** `write=None` (default) follows the location's configured access; `write=True` requires delegated writes (`allow_write=true` on the location); `write=False` requests read-only credentials for delegated modes. Read helpers reuse an already-cached writable/default store session before requesting a new read-only session; explicit `open_obstore(..., write=False)` always requests read-only. Prefix-scoped `open_obstore()` works on S3, GCS, Azure, and `LocalStore`, but raises `TypeError` on `MemoryStore`. Static keys, `client_managed`, `anonymous`, and `local` permissions are not narrowed by the flag.
- **Credential renewal.** Delegated sessions (AWS STS role, GCS impersonation, Azure user-delegation SAS, R2 temporary credentials) renew automatically via `obstore` (30 min read, 15 min read-write) bound to the location UUID and shared across root and prefix-scoped clones. Static credentials do not auto-refresh; reopen the store after key rotation. Never fall back to ambient cloud credentials.
- **Overwrite defaults and write return values:** `download()`, `write_bytes()`, and `upload()` overwrite by default (`overwrite=True`; `download` uses atomic replacement). `write_bytes()` and `upload()` return the canonical `"tbx://<slug>/<path>"` URI. Pass `overwrite=False` to raise `FileExistsError` / `AlreadyExistsError` when preserving existing targets.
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
