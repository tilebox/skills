---
name: tilebox-workflow-authoring
description: "Builds Python Tilebox workflows for Earth observation and geospatial processing, including satellite imagery queries, AOI and time-series pipelines, mosaics, spectral indices, classification, segmentation, change detection, and tiled ML or object detection. Use when implementing or modifying workflow tasks, caches, ExecutionContext clients, local TestRunner tests, or geospatial COG/Zarr/CRS processing code."
license: MIT
compatibility: Requires tilebox-workflows>=0.70 (and tilebox-datasets / tilebox-storage when used by the workflow).
metadata:
  author: tilebox
---

# Writing Tilebox Workflows

Create or modify Python workflow source code, caches, local tests, and geospatial processing logic. For detailed SDK docs, run `tilebox docs search "<query>"` or fetch `https://tilebox.com/docs/workflows/llms.txt`.

Delegate adjacent ownership:
- `tilebox-workflow-releases`: `workflow init`, `--template`, linking clones, `tilebox.workflow.toml`, build/publish/deploy, runners, and cluster variables/secrets (`reference/environments.md`).
- `tilebox-storage`: storage locations, `tilebox.storage.Client`, `open_obstore`, `tbx://`, and dataset assets.
- `tilebox-datasets`: source/auxiliary selection, exact dataset slugs, provider credentials, and schemas.
- `tilebox-workflow-jobs` & `tilebox-workflow-automations`: job execution/debugging and cron/storage automations.

For a new project, initialize via `tilebox workflow init` (`tilebox-workflow-releases`) instead of hand-scaffolding. Keep `tilebox` Python packages current (`reference/dependencies.md`).

## Core Authoring Principles

- **Keep it small and direct:** Deliver runnable Tilebox `Task` classes and runner registration. Expose run-specific choices (AOI, time range, output options) as task inputs; keep display/algorithm defaults in the owning functions. Do not emit extra manifests, sidecars, or web frontends unless requested.
- **Structure by responsibility:** Keep `runner.py` limited to task registration and runner configuration (including `cache=` / `caches=`). Split task modules by responsibility only when helpful.
- **Require task-level parallelism:** Choose an outer fanout axis from outputs and workload (scenes, periods, output products, AOIs, spatial chunks, or model tiles) and submit independent units with `context.submit_subtask(s)`. Never collapse independent outputs into one task with `asyncio.gather`, threads, or local multiprocessing — extra runners can only parallelize separate Tilebox tasks. Use stage barriers (`depends_on=workers`) instead of per-item pairwise chains. Verify the actual job's `task_summaries` and `execution_stats.total_tasks` against the planned graph.
- **Query once and read once:** Query metadata once and store compact selections in `context.cache` (or partition time ranges across leaf tasks). Read each asset's full AOI window once when it fits memory instead of looping over small output blocks.
- **Separate processing from web apps:** Workflows produce COG, Zarr, GeoParquet, or visual artifacts; never generate HTML/CSS/JS bundles inside tasks.

## Define Tasks With `ExecutionContext`

`Task` supplies dataclass behavior; its fields are serialized inputs (limit **2048 bytes** total). Use `def execute` for sync tasks and `async def execute` for async IO (never wrap async calls in `asyncio.run(...)`).

```python
from tilebox.workflows import ExecutionContext, Task


class ProcessScene(Task):
    scene_id: str

    @staticmethod
    def identifier() -> tuple[str, str]:
        return "tilebox.com/example/ProcessScene", "v1.0"

    async def execute(self, context: ExecutionContext) -> None:
        context.display = f"ProcessScene({self.scene_id})"
        context.logger.info("Processing scene", scene_id=self.scene_id)
        # Runner-authenticated clients and job-scoped caches are already attached:
        # context.datasets / context.storage / context.jobs / context.cache
        # context.aio.datasets / context.aio.storage / context.aio.cache
        context.progress("scenes").done(1)
```

Key task rules:
- Use `context.display` and `context.job_id` (deprecated `context.current_task` is superseded).
- Use `context.datasets`, `context.storage`, `context.jobs`, and `context.aio.{datasets,storage,cache,caches}` instead of constructing standalone `Client()` instances inside tasks.
- Use `context.cache` / `context.caches[name]` (and `context.aio.cache`) for job-scoped intermediate state and `open_store()` for raw Zarr/COG intermediates. Do not use deprecated `context.job_cache` or `LocalFileSystemCache`.
- Use native Python, Tilebox, Shapely, `odc.geo`, `pyproj`, `affine`, `rasterio.windows.Window`, or `async_geotiff.Window` types directly as task fields rather than reinventing wrapper dataclasses (`reference/tasks-and-context.md`).
- Keep `identifier()` unbound `(name, vX.Y)` — never encode org, workflow reference, or release ID into task names. Keep identifiers unchanged when copying templates.
- Make retries re-entrant with deterministic output keys and overwrite-safe writes. Use `optional=True` only for non-critical branches.
- Set `context.progress(name).add(n)` in the submitting parent and `.done(1)` in each worker after its unit completes so totals match completions.
- Log structured fields with `context.logger` (`logger.bind`, `logger.exception` + re-raise) and wrap expensive phases with `context.tracer.span(...)`.

## Test Locally Before Publishing

Use `tilebox.workflows.testing.TestRunner` to unit-test individual tasks (`run_task`) and full multi-task DAGs (`run_job`) in-process with `InMemoryStorage`, `InMemoryDatasets`, `InMemoryJobClient`, and an automatic in-memory `Cache` — no live cloud calls or brittle `ExecutionContext` mocks required. Verify serialization round-trips, task fanout, retries, and cache behavior locally, then run `tilebox workflow build-release --json` before publishing. See [reference/tasks-and-context.md](reference/tasks-and-context.md).

## Reference Routing

Read only the references relevant to the task:

| Reference | Use when |
| --- | --- |
| [reference/tasks-and-context.md](reference/tasks-and-context.md) | `ExecutionContext` clients, native serializable task field types, 2048 B limit, workflow scope rules, async event-loop rules, `TestRunner` local testing, and `Runner` / `load_cluster_environment`. |
| [reference/cache-and-state.md](reference/cache-and-state.md) | Workflow Cache API (`Cache`, `context.cache` / `caches` / `aio.cache`, `"msgspec"` vs `"cloudpickle"`, typed `get(..., type=T)`, `.group()`, root-only `open_store()`) and state/artifact boundaries. |
| [reference/dependencies.md](reference/dependencies.md) | `pyproject.toml` / `uv` packaging rules, keeping Tilebox packages current, declaring lazy optional task-input libraries, PyTorch CPU/GPU wheel indexes, and runner-local lazy model weight caches. |
| [reference/geospatial-io.md](reference/geospatial-io.md) | COG vs Zarr format defaults, `async-geotiff` + `window_from_bounds`, `odc.geo.cog.write_cog`, Zarr v3 setup-once & non-overlapping region writes via `zarr.storage.ObjectStore`, and the v0.70 Sentinel-2 COG + SCL example. |
| [reference/geospatial-processing.md](reference/geospatial-processing.md) | CRS & target grids with `odc.geo`, `always_xy=True`, nearest-neighbor QA/SCL resampling, explicit `dst_nodata`, non-square AOI debugging, mask polarity, timelapse stretches, SAR orbit/domain rules, and ML preprocessing. |
| [reference/geospatial-task-graphs.md](reference/geospatial-task-graphs.md) | Required fanout patterns, small output-TIFF vs large granule/chunk mosaic sizing, sum+count distributed means, `GeoboxTiles`/`Index2d` task fields, and time-series/SAR/ML graph shapes. |

## Verification Checklist

1. Every submitted task is registered on `runner`, identifiers/versions match, and root submissions for workflow projects are scoped (`--workflow .` or exact remote reference).
2. Every serialized task input is <=2048 bytes and uses native types rather than wrapper dataclasses or raw arrays/dataframes/local paths.
3. Tasks use `context.display`, `context.datasets`/`storage`/`aio`, and `context.cache` (not deprecated `current_task` or `job_cache`).
4. `TestRunner` tests pass for processing logic and task-graph wiring, `uv sync` succeeds with no editable/local paths, and `tilebox workflow build-release --json` discovers all tasks.
5. For a live run, `task_summaries` match the planned fanout and aggregation stages (progress units and spans are not task fanout).
