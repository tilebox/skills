# External Auxiliary Data Sources

Use this reference when a workflow needs supporting global or regional grids that Tilebox does not index (DEM/elevation, ERA5 weather/climate reanalysis, permanent water/land masks, population). Do not invent Tilebox dataset slugs for external auxiliaries.

## Core Principles

- Prefer analysis-ready Zarr or Icechunk stores for large multidimensional grids, and open lazily to subset only the task AOI, time, variables, and levels. Never download a global store.
- Prefer credentials-free sources when scientifically equivalent, without sacrificing vertical datum, resolution, or variable correctness.
- Keep auxiliary reads in the same task as primary processing when fanout axes match; write an intermediate only when a later stage needs a different chunking or fanout axis.
- Re-open live catalogue pages before coding rather than relying on remembered URLs, group names, or chunk layouts, and validate one bounded read before scaling out.

## Credentials-Free Terrain: Mapterhorn

[Mapterhorn](https://mapterhorn.com/data-access/) publishes a global Copernicus GLO-30 baseline (with higher-resolution regional sources where available) as 512 px lossless WebP XYZ tiles (`EPSG:3857`) encoding elevation in metres as Terrarium RGB (`R * 256 + G + B / 256 - 32768`), with no account or API key.

- **Best for:** Quick terrain visualization, hillshade, contours, and bounded local reads via `https://tiles.mapterhorn.com/{z}/{x}/{y}.webp` (or `pmtiles extract --bbox=...` for larger extracts). Preserve [attribution](https://mapterhorn.com/attribution/).
- **Do not use as a datum-harmonized scientific DEM:** It merges sources with mixed native resolutions and inherited vertical datums in Web Mercator. For terrain correction, hydraulic modeling, or absolute-elevation comparison, use an analysis-oriented Copernicus DEM Zarr/COG source and verify its vertical datum.

## Recommended Auxiliary Catalogues

Evaluate all three when the user has not named a source and pick one default:

| Catalogue | Access model | Useful datasets | Key setup links |
| --- | --- | --- | --- |
| [DestinE Earth Data Hub](https://earthdatahub.destine.eu/catalogue) | DestinE account + Earth Data Hub API key (monthly request quota; restricted Climate DT requires upgraded access) | Copernicus DEM [GLO-30](https://earthdatahub.destine.eu/collections/copernicus-dem/datasets/GLO-30) / [GLO-90](https://earthdatahub.destine.eu/collections/copernicus-dem/datasets/GLO-90) (DSM, metres above geoid); [ERA5](https://earthdatahub.destine.eu/collections/era5) & ERA5-Land Zarr v3; CMIP6 | [Getting started](https://earthdatahub.destine.eu/getting-started), [Login](https://earthdatahub.destine.eu/login), [API keys](https://earthdatahub.destine.eu/quota-api-keys#my-personal-access-tokens) |
| [Earthmover Marketplace](https://app.earthmover.io/marketplace) | Arraylake account, org, and listing subscription (free or paid) | Free and daily-updated ERA5 in Icechunk, weather/climate, EO grids | [Data-user guide](https://docs.earthmover.io/marketplace/data-users), [API keys](https://docs.earthmover.io/setup/org-access) |
| [Source Cooperative](https://source.coop/products) | Current public products are readable anonymously via standard URLs; restricted/direct-cloud may need auth | Public Zarr, COG, GeoParquet, PMTiles, land cover, buildings, fields, weather | [Docs](https://docs.source.coop/) |

## Credentials And Verification

- For DestinE and Earthmover, guide the user to create an API key and store it in `.netrc` or a Tilebox cluster secret (`tilebox variable`) rather than embedding tokens in URLs, code, task inputs, or release files.
- Before authoring, record variable units/semantics (static vs. observed vs. reanalysis; DSM vs. DTM), resolution, vertical datum, chunking, license/quota, alignment/resampling rule relative to primary imagery, and one verified bounded read.
