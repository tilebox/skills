# Geospatial Task Graphs And Fanout Patterns

## Task-Level Parallelism Is Required

Choose the outer fanout axis from outputs and workload (independent output products, periods, scenes/granules, AOIs, spatial chunks, or model tiles) and submit independent units with `context.submit_subtask(s)`. Never collapse independent outputs into one task using loops, `asyncio.gather`, threads, or multiprocessing merely because the first run is small — extra runners only scale separate Tilebox tasks.

Distinguish task scheduling units from GeoTIFF blocks, Zarr chunks, and in-memory compute chunks. Size task units to amortize open/scheduling overhead, fit all temporary arrays within worker memory at the target concurrency, and align with Zarr/output blocks where practical. Use `odc.geo.geobox.GeoboxTiles` + `Index2d` or native `Window` objects directly as task fields.

## Mosaic Sizing Rules

Choose the graph shape by working-set size, preserving the exact requested compositing rule across both shapes:

1. **Small multi-output mosaics (fits per-worker memory):** Fan out **by output raster** (for example, before/after RGB and NBR = 4 parallel mosaic workers, followed by delta/overlay tasks depending on their producers). Each output worker may read its few required bands/granules concurrently with `asyncio.gather` and mosaic in memory — no per-granule tasks or Zarr intermediate needed.
2. **Large mosaics / large input sets:** Fan out **by granule** (splitting oversized granules into bounded windows), writing aligned chunks into a Zarr rendezvous (`context.cache.open_store()`), then submit **one reducer task per output spatial chunk** with a single stage barrier (`depends_on=granule_workers`).
   - For a distributed **mean** mosaic, accumulate per-pixel valid sums and valid counts, then divide where `count > 0` (keeping `count == 0` as nodata). Never average partial means without their counts.

## Common Geospatial Graph Shapes

- **Time-series / timelapse:** `Root` (query once, select/group, cache metadata, add progress total) → `Period / Product / Scene workers` (read bounded AOI, mask/calibrate/align, write frame/Zarr region, `progress.done(1)`) → optional `Chunk reducers` (`depends_on=workers`) → `Finalize / Encode` (check completeness/ordering, write final COG or MP4/WebM).
- **SAR pairwise change / maritime:** `Root` (query compatible orbit/pass/polarization acquisitions) → optional `Preprocess` per acquisition (only if not already analysis-ready) → `Spatial chunk / detector tile workers` (halos for overlapping detections) → `Aggregate & Publish` (validate coverage, deterministically deduplicate overlapping vectors, publish COG/GeoParquet).
- **Geospatial ML inference:** `Root` (store large AOI externally, initialize Zarr schema once, submit tile `GeoboxTiles` + `Index2d` tasks) → `Tile inference workers` (read tile + halo, lazy `@lru_cache` model, crop halo, write deterministic non-overlapping Zarr region or per-tile GeoParquet) → `Aggregate & Publish` (`depends_on=tile_workers`).
- **Global statistics:** Workers emit compact mergeable summaries (counts, sums, min/max, histograms, sketches) into `context.cache`; reducers combine summaries via a bounded tree rather than gathering raw pixels.

## Stage Barriers And Verification

- Prefer one shared stage barrier (`depends_on=all_stage_a_handles`) over thousands of pairwise `B[i] -> A[i]` dependencies. Depend on a single producer only when one downstream task consumes solely that producer.
- Add `context.progress(stage).add(n)` in the submitting task and call `.done(1)` in each worker only after its output is durably written.
- Record the expected graph shape before coding and verify `execution_stats.total_tasks` and `task_summaries` on a representative job; progress units and child spans do not prove task fanout.
