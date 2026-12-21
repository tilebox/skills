# Tasks, ExecutionContext, Scope, And Testing

## `ExecutionContext` Surface

Every task's `execute(self, context: ExecutionContext)` receives runner-authenticated clients and job-scoped caches automatically:

- **Sync clients & cache:** `context.datasets` (`tilebox.datasets.Client`), `context.storage` (`tilebox.storage.Client`), `context.jobs` (`JobClient`), `context.cache` (`CacheView`), `context.caches` (`Mapping[str, CacheView]`).
- **Async clients & cache (`context.aio`):** `context.aio.datasets`, `context.aio.storage`, `context.aio.cache`, `context.aio.caches`. (There is no `context.aio.jobs`.)
- **Task metadata & observability:** `context.display` (read/write string label for logs and job graphs), `context.job_id` (`UUID`), `context.progress(label)` (`.add(n)` / `.done(n)`), `context.logger` (`.bind(...)`, `.info(...)`, `.exception(...)`), `context.tracer.span(name)`, `context.runner_context`.

## Native Serializable Task Input Types

Complete serialized input per task is limited to **2048 bytes**. Pass compact IDs, parameters, cache keys, object keys, and supported value types — never arrays, dataframes, xarray objects, large GeoJSON, credentials, clients, open files, or machine-local paths.

Use existing native types directly instead of recreating wrapper dataclasses or ad hoc tuples/dicts:

| Category | Supported native types |
| --- | --- |
| Python | Primitives, containers, unions, `Optional`, `Literal`, `Annotated`, `Enum`, nested dataclasses, `TypedDict`, `datetime` (use timezone-aware), `date`, `time`, `timedelta`, `UUID`, `Decimal`, `bytes`/`bytearray`, `Path`/`PurePath`, `ZoneInfo` |
| Tilebox | `TimeInterval` / `IDInterval` (`tilebox.query` or `tilebox.datasets.query`), `SpatialFilter` (`tilebox.datasets.data.data_access`), `AssetCollection`, `Asset` |
| Shapely | Geometry subclasses (points, polygons, multipolygons, collections) for CRS-free geometry |
| ODC Geo | `Geometry`, `BoundingBox`, `CRS`, `GeoBox`, `GeoboxTiles`, `Index2d`, `Shape2d`, `Resolution`, `XY`, `AnchorEnum` |
| Raster & projections | `pyproj.CRS`, `affine.Affine`, `rasterio.windows.Window`, `async_geotiff.Window` |
| Protobuf | `protobuf-py` `Message` subclasses (single-field tasks serialize as binary protobuf; multi-field tasks serialize as JSON — for Python↔Go interop, match field names to Go `json:"..."` tags or use one shared protobuf `Message` field) |

Serializers for optional libraries load lazily, so declare every imported library explicitly in `pyproject.toml` (`dependencies.md`).

```python
from odc.geo import Index2d
from odc.geo.geobox import GeoboxTiles
from tilebox.workflows import ExecutionContext, Task


class ProcessTile(Task):
    tiles: GeoboxTiles
    tile_index: Index2d

    def execute(self, context: ExecutionContext) -> None:
        tile_geobox = self.tiles[self.tile_index]
        output_roi = self.tiles.roi[self.tile_index]
```

## Versioning, Subtasks, Optional Branches, And Scope

- Default `identifier()` is `(ClassName, "v0.0")`. Stable tasks override `@staticmethod def identifier() -> tuple[str, str]` with `vX.Y`. A runner at `v1.5` can execute `v1.3` tasks (minor = compatible); bump major for breaking input or behavior changes.
- `context.submit_subtask(task, depends_on=..., cluster=..., max_retries=0, optional=False)` submits one child; `context.submit_subtasks([...], ...)` submits a homogeneous batch and returns `list[FutureTask]`. `depends_on` only accepts sibling subtasks submitted in the same `execute()` call; downstream tasks wait until every upstream dependency **and its entire recursive subtree** finishes. Prefer shared stage barriers over large pairwise `B[i] -> A[i]` chains.
- **Optional branches:** Marking a subtask `optional=True` turns its whole subtree into an optional branch. On failure (after retries exhaust), Tilebox marks the failing task `FAILED_OPTIONAL` and remaining queued tasks inside the closest optional ancestor `SKIPPED`, while sibling/downstream work outside that branch continues.
- **Scope rules:** Release discovery stores unbound `(name, version)` pairs; execution binds the workflow UUID. Always submit workflow-project roots scoped (`--workflow .` / exact remote reference in CLI, or `client.jobs().submit(..., workflow=ref)` in Python — Python does not accept `"."`). `context.submit_subtask(s)` automatically inherits the executing parent's workflow scope; calling `context.jobs.submit(...)` starts a separate root job and needs its own explicit `workflow=`. Do not invent `workflow=` arguments on `submit_subtask(s)` or `Runner.connect_to`.

## Shared Worker State (`RunnerContext`)

For expensive once-per-worker initialization (ML models, DB pools), subclass `tilebox.workflows.data.RunnerContext` and pass `context=MyContext` to `Runner(...)`; tasks read it via `context.runner_context`. Under `--runtime-process-mode shared`, one `RunnerContext` is shared across threads, so keep shared objects read-only or thread-safe.

## Async Execution And Event Loops

Define `async def execute(self, context: ExecutionContext) -> None` whenever awaiting `context.aio.*` or async HTTP/IO libraries. Never call `asyncio.run(...)` inside a sync task.

Each async `execute` call runs on a fresh event loop. Use `context.aio.storage` / `context.aio.datasets` / `context.aio.cache` (all safe across task executions and event loops), and create/close third-party loop-bound HTTP clients within `execute`. Bound concurrent requests inside a worker with a semaphore or batches. Keep `runner.run_all()` and `runner.run_forever()` in synchronous runner entrypoints.

## Local Unit & Graph Testing (`tilebox.workflows.testing`)

Use `TestRunner` to verify task serialization round-trips, subtask graphs, retries, cache reads/writes, and dataset/storage interactions locally without touching the Tilebox API:

```python
from tilebox.workflows.testing import InMemoryDatasets, InMemoryStorage, TestRunner

storage = InMemoryStorage()
datasets = InMemoryDatasets()
datasets.add("open_data.aws_earth.sentinel2", "L2A", query=sample_xr_dataset)

test_runner = TestRunner(
    tasks=[BuildMosaic, ProcessTile, PublishSummary],
    storage=storage,
    datasets=datasets,
)  # defaults to an isolated in-memory Cache

# Single task (no subtasks executed)
task_res = test_runner.run_task(ProcessTile(...))

# Full subtask DAG (honors depends_on, max_retries, optional, serialization)
job_res = test_runner.run_job(BuildMosaic(...))
assert job_res.state.name == "COMPLETED"
assert len(job_res.get_tasks(ProcessTile)) == 4
assert storage.exists("tbx://outputs/runs/mosaic.tif")
```

- `TestRunner` round-trips every task through real serialization (catching >2048 B inputs and unsupported types immediately) and rejects unregistered tasks when `tasks=[...]` is provided.
- `InMemoryStorage` mirrors `tilebox.storage.Client`: `exists("tbx://<slug>/<path>")`, `list_keys("tbx://<slug>[/<prefix>]")`, and `storage[slug]` handles all work in tests, and `TestRunner` resolves `StorageEventTask.once("tbx://...")` slugs automatically against `TestRunner(storage={"slug": ...})`.
- Pass `storage=tmp_path` or `storage={"outputs": tmp_path}` to test against local directories, `runner_context=MyContext(...)` to test custom `RunnerContext` subclasses, `test_runner.context(display="...")` to unit-test helper functions directly, and `raise_on_failure=False` to assert failure/skip behavior.

## Runner Registration And Direct Runners

For release-based projects, expose a `Runner` object without starting it at import time:

```python
from tilebox.workflows import Runner

runner = Runner(
    tasks=[BuildMosaic, ProcessTile, PublishSummary],
    cache="tbx://workflow-cache/cache",
)
```

For an explicitly requested direct Python runner (the only case that uses unscoped submissions):

```python
from tilebox.workflows import Client

client = Client()
client.jobs().submit("local-test", BuildMosaic(...))  # deliberately unscoped for direct runner
runner.connect_to(client).run_all()
```

`runner.connect_to(client, cluster=..., load_cluster_environment=True)` (and `client.runner(...)`) loads the target cluster's managed environment variables and secrets into `os.environ` during `RunnerContext` init and task execution, restoring `os.environ` on exit. Pass `load_cluster_environment=False` only when opting out or targeting older backends without `GetClusterRunnerEnvironment`.
