---
name: tilebox-datasets
description: "Discovers, selects, inspects, queries, and manages Tilebox datasets and external auxiliary grids. Use when choosing Earth observation or supporting DEM, weather, climate, QA, or land-mask data from a requested target product—even if no dataset is named—or when evaluating coverage, resolution, collections, schemas, enum fields, datapoints, provider credentials, dataset creation, or schema updates."
license: MIT
compatibility: Requires the tilebox CLI and $TILEBOX_API_KEY for CLI operations. Python Client() supports rate-limited anonymous Open Data queries without a key.
metadata:
  author: tilebox
---

# Managing Tilebox Datasets

Use this skill to choose Earth observation datasets and external auxiliary grids from target-product requirements, and to inspect, query, design, and update Tilebox datasets.

- For reading/writing object bytes, COG windows, Zarr stores, or `tilebox storage-location`, use `tilebox-storage`.
- For onboarding a new STAC catalog, provider XML/JSON source, object-store prefix, or COG file tree and implementing its converter, use `tilebox-ingesting-datasets`.
- For exact CLI flags and JSON shapes, run `tilebox agent-context dataset --output-schema`. For full API/CQL2 reference, run `tilebox docs search "datasets ..."` or fetch `https://tilebox.com/docs/datasets/llms.txt`.

## Select A Dataset From The Target Product

When the user asks for an Earth observation product without naming a dataset, own the selection instead of asking them to pick from unfamiliar slugs:

1. Translate the product into modality, level, bands/polarizations, spatial resolution, time range, revisit, cloud tolerance, and QA needs.
2. Read [reference/open-data-selection.md](reference/open-data-selection.md) for the product matrix, verified Tilebox slugs, and access classes.
3. Verify candidates live with `tilebox dataset list --json` and `tilebox dataset get <slug> --json`, then query a small AOI/time sample to confirm collections, fields, coverage, and asset keys.
4. Read [reference/provider-access.md](reference/provider-access.md) before coding source byte access, and tell the user what Tilebox indexes vs. where payload bytes live and whether credentials or requester-pays charges apply.
5. Select one default; do not silently combine sensors (mixing Sentinel-2 and Landsat requires explicit grid, radiometric, and spectral harmonization).

Default rules:
- **Optical multispectral:** Default to credentials-free `open_data.aws_earth.sentinel2`, collection `L2A`, when 10/20/60 m resolution and cloud limits fit.
- **SAR amplitude/backscatter:** Default to credentials-free `open_data.aws_earth.sentinel1`, collection `GRD`, over legacy `open_data.copernicus.sentinel1_sar` whenever GRD fits. Use Copernicus SLC collections only for interferometry, coherence, or deformation.
- **Commercial open-data samples** (`open_data.capella.sar`, `open_data.iceye.sar`, `open_data.planet.tanager`, `open_data.satellogic.earth_view`, `open_data.umbra.sar`, `open_data.wyvern.dragonette`): Curated, sparse, or time-limited coverage. Use when requested and live-verified over the AOI/time; never select them as broad defaults.

## Select External Auxiliary Data

When a workflow needs DEM, weather/climate reanalysis, land/water masks, or population grids that Tilebox does not index, read [reference/auxiliary-data-sources.md](reference/auxiliary-data-sources.md). Strongly prefer analysis-ready Zarr/Icechunk grids (DestinE Earth Data Hub, Earthmover Marketplace, Source Cooperative) or Mapterhorn for quick terrain visualization, and subset lazily to the task AOI rather than downloading global stores. Distinguish external global auxiliaries from per-scene layers (Sentinel-2 SCL, Landsat QA) that ship with the primary imagery.

## Separate Metadata, Source Storage, And Output Storage

Keep three access layers explicit:

1. **Tilebox API:** Metadata queries and workflow operations. Anonymous rate-limited Open Data reads work in Python `Client()` without a key; Go and the CLI require `TILEBOX_API_KEY`.
2. **Source storage:** Provider-hosted imagery bytes (public unsigned, provider-authenticated, requester-pays, or restricted).
3. **Output storage:** Local disk for single-process quickstarts, or a registered shared storage location (`tilebox-storage`) for remote/distributed workflows.

Never ask the user to paste secrets into chat or place credentials in task inputs, workflow caches, logs, source control, or release artifacts. For managed or direct workflow runners, store provider keys as cluster secrets (`tilebox variable` via `tilebox-workflow-releases` → `reference/environments.md`).

## Schema Design And Evolution

- **Kinds:** `temporal` (`time`, `id`, `ingestion_time` added automatically) or `spatiotemporal` (also adds `geometry`). Never include required fields in custom schema input; dataset kind cannot change even when empty.
- **Custom fields:** `snake_case` names; types `string`, `bytes`, `bool`, `int32`, `int64`, `uint64`, `float64`, `Duration`, `Timestamp`, `UUID`, `Geometry`, `enum`, and well-known STAC messages (`Assets`, `Links`, `Storage`, `Authentication`). Default bounded integers (dimensions, counts, indices) to `int32` (ProtoJSON renders `int64` as strings). Always add `description` and `example_value` because they power automatic dataset docs.
- **File assets (`tbx://` default):** Pass plain `"tbx://<slug>/<path>"` URI strings directly to `Asset(primary=...)` for files in a Tilebox storage location (requires only an `Assets` field, no `Storage`/`Authentication` registries; use `AssetLocation` only when attaching STAC `storage_schemes`, `authentication_schemes`, or `alternate_name`). In Python, pass `list[Asset]` or `AssetCollection` directly to `"assets"` in `collection.ingest(...)`.
- **Display title & limits:** Add `"roles": ["primary_title"]` on one human-readable string field (such as `stac_id`) for Console labels. Platform limits: 100 collections/dataset, 2 queryable `string` fields (≤1,024 chars), 64 filter expressions / 256 AST nodes / 8 nesting levels, and 8,192-datapoint auto-batched ingest/delete.
- **Safe schema updates on non-empty datasets:** Append non-queryable fields, append new enum values at the end of an existing vocabulary, and update `name`/`summary`/`description`. Renaming, removing, retyping, reordering enum values, or changing queryability is rejected unless all collections (including restorable soft-deleted ones) are empty. Schema updates replace the full custom schema; always start from the current schema.
- **Dataset description:** Treat `--description-file` as product documentation for data users (coverage, license, asset families, access, usage example).

## Enum Fields Rules

Use `"type": "enum"` with `"enum_values": [...]` (and optional `"repeated": true`, `"queryable": true`) for closed vocabularies.

- **Limits & casing:** 1 to 100 unique nonempty public strings per field (<=128 Unicode code points), preserving exact spelling/case/punctuation. Enum fields do not consume the two-queryable-string allowance.
- **API field naming:** Schema input uses `enum_values`; `tilebox dataset get --json` outputs `enumValues`. Always inspect `enumValues`, `repeated`, and `queryable` live before querying.
- **Filters:** Use exact public strings (never protobuf numbers or generated symbols). Scalar enums support `=` / `<>` / `IS NULL` / `IS NOT NULL`. Repeated enums use CQL2 `A_CONTAINS(col, ('a', 'b'))` (all) and `A_OVERLAPS(col, ('a', 'b'))` (any) in CLI, or Python `field("col").contains("a")` / `.contains_all([...])` / `.contains_any([...])`.
- **Presence & deduplication:** Missing/empty repeated lists act as empty sets, so negated membership includes them (unlike scalar `!=` which excludes nulls under 3-valued logic unless ORed with `IS NULL` / `.is_null()`). The backend deduplicates repeated enum lists keeping first-occurrence order. Python returns repeated enums as a 1D xarray object column with a `list[str]` per row (no padded extra dimension).
- **Evolution:** Append-only on non-empty datasets. Refresh Python dataset objects and regenerate Go types after vocabulary updates. Never silently map unknown values to `0` or `UNSPECIFIED`.

## Querying And SDK Notes

CLI quick reference (run `tilebox agent-context dataset query --output-schema` for all flags):

```bash
tilebox dataset list --json
tilebox dataset get <slug> --json
tilebox dataset collection list --dataset <slug> --json
tilebox dataset query <slug> --collections L2A --last 14d --filter "cloud_cover < 10" --limit 50 --json
tilebox dataset find <slug> <datapoint-id> --json
tilebox dataset generate --slug <slug> --out ./protogen --package tilebox.v1 --json
```

Key CLI, Python, and Go query rules:
- **Time filters:** Intervals are half-open `[start, end)` by default. Omit `temporal_extent` (or either bound: `(start, None)`, `(None, end)` in Python; zero `time.Time{}` in Go; omit `--after`/`--before`/`--last` in CLI) for open-ended queries. Pass a single timestamp for exact millisecond matching, or `TimeInterval(..., end_inclusive=True)` from `tilebox.datasets.query` for inclusive upper bounds.
- **Spatial extents & filter modes (push containment server-side):** Pass a WGS84 `Polygon` or `MultiPolygon` (or GeoJSON `Feature` wrapping one); never combine `--spatial-extent` and `--spatial-extent-file`, or `--last` with `--after`/`--before`. Choose the spatial relation server-side instead of filtering with `shapely.contains` locally:
  - `intersects` (default): datapoint overlaps the AOI.
  - `geometry_contains_filter`: datapoint footprint completely encloses the AOI (e.g. a single scene covering a small site without mosaicking).
  - `filter_contains_geometry`: AOI completely encloses the datapoint footprint.
  - Coordinate system: `spherical` (default 3D S2) or `cartesian` (2D planar lat/lon).
  - **Syntax:** Python `spatial_extent={"geometry": aoi, "mode": "geometry_contains_filter"}` (or `SpatialFilter` with optional `coordinate_system="spherical"|"cartesian"`); CLI `--spatial-extent-intersection-mode intersects|filter-contains-geometry|geometry-contains-filter` and `--spatial-extent-coordinate-system spherical|cartesian`; Go `datasets.WithSpatialExtentFilter(&query.SpatialFilter{Geometry: aoi, Mode: datasetsv1.SpatialFilterMode_SPATIAL_FILTER_MODE_GEOMETRY_CONTAINS_FILTER})`.
  - **Complexity limits:** Query polygons allow at most **200 vertices/ring**, **5 sub-polygons** per `MultiPolygon`, and **4 holes** per polygon; simplify complex boundaries (`.simplify()`) before querying.
- **Collections, ID lookups, and `skip_data`:** Omit `collections` on `dataset.query()` / CLI to query across all collections. Fetch a known UUID with `dataset.find(id)` / `collection.find(id)` (`GetInto` in Go). Pass `skip_data=True` (`datasets.WithSkipData()` in Go) to return only `time`, `id`, and `ingestion_time` at double page size (131,072) — ideal for counts, existence checks, and bulk `collection.delete(query_result)`.
- **Python `filter=`:** Build one expression with `tilebox.datasets.field()` combined via `&`, `|`, `~` (parenthesize comparisons; never Python `and`/`or`/`not`). Three-valued logic excludes nulls on `!=` and `~` unless ORed with `.is_null()`.
- **Lazy asset decoding:** `Assets`, `Links`, `Storage`, and `Authentication` columns return compact `LazyMessage` wrappers. `AssetCollection.from_datapoint(one_datapoint)` unwraps them automatically; pass exactly one scalar datapoint (via `iter_datapoints(data)` or `data.isel(time=0)`), never a multi-time dataset.
- **Python Open Data discovery:** Print `client.datasets().open_data` (a `Group` is not iterable with `for ds in ...`), or use `tilebox dataset list --json`. Datasets clients share connection pools and do not need `.close()` or context managers.
- **Go SDK:** Initialize with `datasets.NewClient(client.New())`. Use `QueryInto` / `QueryPage`; for custom enum strings, use `datasets.NewDatapointDescriptor(dataset)` + `datasets.UnmarshalDatapoint` (generated protobuf `.String()` emits enum symbols, not declared strings).
- **Collections & idempotency:** Use `--if-not-exists` on `collection create` and `--if-missing-ok` on `collection delete`. Confirm before deleting collections — deleting a collection permanently removes all datapoints inside it.

## References

- [reference/open-data-selection.md](reference/open-data-selection.md) — Target-product matrix, verified open-data slugs, commercial sample caveats, and ranking criteria.
- [reference/provider-access.md](reference/provider-access.md) — Payload access setup, official registration links, and legacy client exceptions for AWS Earth Search, Copernicus Data Space, USGS Landsat, and ASF.
- [reference/auxiliary-data-sources.md](reference/auxiliary-data-sources.md) — External DEM, weather, climate, and mask catalogues (Mapterhorn, DestinE Earth Data Hub, Earthmover Marketplace, Source Cooperative).
