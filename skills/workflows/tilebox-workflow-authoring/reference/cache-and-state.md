# Workflow Cache And State Boundaries

## Configuring Caches On `Runner`

Configure a default cache (`cache=`) or multiple named caches (`caches={...}`) on `Runner(...)` or `client.runner(...)` (mutually exclusive — never pass both). Target types accepted directly or wrapped in `Cache(target, *, codec="msgspec")`: a `"tbx://<slug>"` or `"tbx://<slug>/<prefix>"` URI string, a storage location `UUID`, a local `Path`, or a writable `obstore` store (`MemoryStore`, `LocalStore`, `S3Store`, etc.). Bare slug strings like `"workflow-cache"` raise `ValueError`, and `Cache` has no `prefix=` parameter — encode any prefix directly in the `tbx://` URI.

```python
from pathlib import Path
from tilebox.workflows import Cache, Runner

# Single default cache backed by a saved Tilebox storage location (use /cache on shared buckets)
runner = Runner(tasks=[PlanScenes, ProcessScene], cache="tbx://workflow-cache/cache")

# Local development cache backed by a directory
local_runner = Runner(tasks=[PlanScenes, ProcessScene], cache=Path("./.cache"))

# Multiple named caches with distinct URI prefixes or codecs
multi_runner = Runner(
    tasks=[PlanScenes, ProcessScene],
    caches={
        "default": "tbx://workflow-cache/cache",
        "scratch": Cache("tbx://workflow-cache/tmp", codec="cloudpickle"),
    },
)
```

## Reading And Writing In Tasks

Access the default cache via `context.cache` (sync) or `context.aio.cache` (async), and named caches via `context.caches["scratch"]` or `context.aio.caches["scratch"]`. Sync and async views share the same backing store, codec, and job namespace, so sync producers and async consumers interoperate directly.

```python
from dataclasses import dataclass
from tilebox.workflows import ExecutionContext, Task


@dataclass
class SceneSelection:
    scene_ids: list[str]
    epsg: int


class PlanScenes(Task):
    def execute(self, context: ExecutionContext) -> None:
        context.cache["selection"] = SceneSelection(["S2A_001", "S2B_002"], epsg=32633)
        context.cache.group("metrics")["count"] = 2


class ProcessScene(Task):
    async def execute(self, context: ExecutionContext) -> None:
        # Always pass type=... when reading back dataclasses or custom native types:
        sel = await context.aio.cache.get("selection", type=SceneSelection)
        optional_val = await context.aio.cache.get("missing", None, type=SceneSelection)
        count = await context.aio.cache.group("metrics").get("count", 0)
```

Sync operations: `cache[k] = v`, `cache[k]`, `cache.get(k, default=..., *, type=...)`, `k in cache`, `del cache[k]`, `cache.group(name)`, `cache.keys()`, `cache.groups()`, `cache.items()`.
Async operations: `await cache.set(k, v)`, `await cache.get(k, default=..., *, type=...)`, `await cache.contains(k)`, `await cache.delete(k)`, `cache.group(name)` (sync, no I/O), `async for k in cache.keys() / groups() / items()`.

### Raw `obstore` Escape Hatch (`open_store()`)

For large binary or chunked intermediates (Zarr cubes, intermediate COGs, Parquet files), call `open_store()` on the **root** cache view (`store = context.cache.open_store()` or `store = await context.aio.cache.open_store()`). It returns a native `obstore` store scoped to `<YYYYMMDD>/<job-id>/<cache-name>/raw/` directly beneath the target's path (no implicit `cache/` segment: `"tbx://results/cache"` writes under `cache/<YYYYMMDD>/...`, while `"tbx://results"` writes at the bucket root) — isolated from `entries/` so `keys()`/`items()` never scan raw chunks, and bucket lifecycle rules can expire old `<YYYYMMDD>` job caches cleanly.

```python
import zarr

store = zarr.storage.ObjectStore(await context.aio.cache.open_store())
group = zarr.open_group(store, path="mosaic.zarr", mode="a")
```

## Sharp Cache Gotchas

- **`get(key)` raises `KeyError` without a default.** Unlike `dict.get`, `context.cache.get("missing")` raises `KeyError`. Pass an explicit default (`cache.get("missing", None, type=MyModel)`) whenever absence is expected.
- **Pass `type=T` with `"msgspec"` (default codec).** `"msgspec"` supports everything valid as a `Task` field (dataclasses, `AssetCollection`, `Asset`, shapely, `odc.geo`, `TimeInterval`, `Path`, plus raw `bytes`). Without `type=T`, JSON payloads decode as plain `dict`/`list`.
- **Opt-in `"cloudpickle"` & custom `CacheCodec`:** `"cloudpickle"` requires installing `cloudpickle` explicitly in `pyproject.toml` and should be used only when all bucket writers are trusted and share the same Python/package release (`"msgspec"` rejects cloudpickle blobs by design). Custom `CacheCodec` objects need `dumps(value) -> bytes` and `loads(data) -> Any` (and optional `loads_typed(data, target_type)`).
- **`open_store()` is root-only.** Nested `cache.group("x")` does not expose `open_store()`.
- **Job-scoped and last-writer-wins:** Entries are scoped to `<job-id>` (retries and sibling tasks share them; different jobs do not). There is no distributed locking or automatic memoization — prefer one writer per key and enforce ordering with `depends_on`.
- **Backend differences:** `del cache[k]` raises `KeyError` on missing keys for `LocalStore`/`MemoryStore`, but S3 `DeleteObject` succeeds idempotently. `MemoryStore` retains only the 32 most recently used jobs per cache per runner (use it for local dev/tests only).
- **No `"default"` fallback:** Accessing `context.cache` when only named caches exist (without `"default"`) raises `NoCacheError`. All runners participating in a job must agree on cache names, targets, and codecs.

## Choosing The Right State Boundary

| Boundary | Use for | Rules |
| --- | --- | --- |
| **Task fields** | IDs, bounds, grid/window descriptors, small config, object/cache keys | <=2048 bytes total serialized; no arrays, dataframes, large GeoJSON, credentials, or local paths |
| **Workflow `Cache` (`entries`)** | Selected scene metadata, `AssetCollection`s, compact reduction summaries, intermediate metrics | Job-scoped; logical keys without leading/trailing `/`, `..`, or `\\`; deterministic per-producer keys |
| **Workflow `Cache` (`open_store()`)** | Job-scoped intermediate Zarr cubes, tiled rasters, binary intermediates | Root view only; Zarr non-overlapping region writes; lifecycle-cleanable via `<YYYYMMDD>/<job-id>` prefix |
| **Saved storage location (`context.storage`)** | Final durable COGs, Zarr products, Parquet outputs, cross-job artifacts | `tbx://<slug>/<path>` URIs or `context.storage[loc]` handles (`write_bytes` / `upload` / `open_obstore`); deterministic overwrite-safe keys |
| **Runner-local cache (`~/.cache/...`)** | Large immutable ML checkpoints or static reference weights | Lazy-download on first use, validate checksum/size, never assume warm cache (`dependencies.md`) |
