# Open-Data Dataset Selection

Use this reference when the user asks for an Earth observation product without naming a dataset. Always verify candidate slugs, collections, fields, asset keys, and AOI/time coverage against the live Tilebox catalog (`tilebox dataset list --json`, `tilebox dataset get <slug> --json`, plus a small sample query).

## Target-Product Matrix

| Target product | Default | Alternatives | Switch to alternative when | Avoid default when |
| --- | --- | --- | --- | --- |
| Cloud-free optical timelapse, mosaic, RGB, or false color | `open_data.aws_earth.sentinel2` `L2A` | USGS Landsat 8/9 `L2_SR`; `open_data.copernicus.sentinel2_msi` | Pre-2015 history, 30 m continuity, or explicit Copernicus SAFE layout is needed | Sub-10 m object/building detail is needed or clouds block all acquisitions |
| NDVI / vegetation-index time series | `open_data.aws_earth.sentinel2` `L2A` | Landsat 8/9 `L2_SR` | Multi-decade history outweighs 10–20 m detail and harmonization is explicitly requested | Target variable cannot be derived from surface reflectance |
| Crop, forest, land-cover, burn-scar, or surface change | `open_data.aws_earth.sentinel2` `L2A` | Landsat 8/9 `L2_SR`; Sentinel-1 SAR as complement | Longer baseline or cloud-penetrating structure/moisture evidence matters | Request is for active fire, deformation, or cloudy flood mapping |
| Multi-decade optical record | `open_data.usgs.landsat8_oli_tirs` / `landsat9_oli_tirs` `L2_SR` (plus Landsat 1–7 archives) | Sentinel-2 `L2A` for recent years | Recent 10–20 m detail matters more than archive depth | User expects credentials-free access or 10 m resolution |
| Flood or open-water extent under clouds | `open_data.aws_earth.sentinel1` `GRD` | Sentinel-2 / Landsat for clear-sky context | Clear optical imagery exists and is sufficient | Unvalidated backscatter thresholds ignore terrain/urban/wind confounders |
| Surface deformation / interferometry (InSAR) | SLC collection in `open_data.copernicus.sentinel1_sar` | Historical `open_data.asf.*` SAR archives | Historical mission coverage is required | Only GRD amplitude is available (no phase) |
| Ship or maritime detection | `open_data.aws_earth.sentinel1` `GRD` (verify target size vs. resolution) | Optical imagery; `open_data.asf.*` | Target size, sea state, period, or detector requires another sensor | GRD pixels cannot resolve the target vessel class |
| Active fire (FRP) or land surface temperature | Relevant `open_data.copernicus.sentinel3_slstr` collection (inspect live) | Landsat 8/9 `L2_ST` | Finer thermal spatial detail matters more than daily revisit | User meant post-fire burn scar rather than active heat |
| Ocean/land color or water quality | Relevant `open_data.copernicus.sentinel3_olci` collection (inspect live) | Sentinel-2 `L2A` for small inland/coastal sites | Higher spatial detail outweighs OLCI spectral/revisit properties | Requested constituent cannot be estimated from reflectance |
| Atmospheric composition / trace gases | Relevant `open_data.copernicus.sentinel5p_tropomi` collection (inspect live) | Other live atmospheric datasets | Specific constituent or resolution needs another instrument | User expects local surface concentrations |

## Verified Open-Data Catalog

Tilebox indexes metadata and asset locations; the payload provider hosts the bytes.

| Dataset slug | Mission / live collections | Payload provider & format | Source access | Notes |
| --- | --- | --- | --- | --- |
| `open_data.aws_earth.sentinel2` | Sentinel-2 MSI (`L2A`) | Element 84 AWS Earth Search; COGs (S3 + HTTPS) | Public unsigned | Default optical source; no AWS credentials |
| `open_data.aws_earth.sentinel1` | Sentinel-1 SAR (`GRD`) | Element 84 AWS Earth Search; polarization COGs + SAFE metadata (S3 + HTTPS) | Public unsigned | Default SAR amplitude source; GRD only (no SLC phase) |
| `open_data.copernicus.sentinel2_msi` | Sentinel-2 MSI archive | Copernicus Data Space; SAFE/JP2 | Copernicus account + S3 keys | Use only when Copernicus archive/layout is explicitly needed |
| `open_data.copernicus.sentinel1_sar` | Sentinel-1 (`GRD`, `SLC`, `OCN`, `RAW`, some COGs) | Copernicus Data Space | Copernicus account + S3 keys | Legacy for GRD; required for Sentinel-1 SLC/InSAR |
| `open_data.copernicus.sentinel3_slstr` | Sentinel-3 SLSTR (FRP, LST, WST, radiance) | Copernicus Data Space | Copernicus account + S3 keys | Coarser thermal/fire products |
| `open_data.copernicus.sentinel3_olci` | Sentinel-3 OLCI | Copernicus Data Space | Copernicus account + S3 keys | Ocean/land color |
| `open_data.copernicus.sentinel5p_tropomi` | Sentinel-5P TROPOMI | Copernicus Data Space | Copernicus account + S3 keys | Coarse atmospheric columns |
| `open_data.usgs.landsat8_oli_tirs` / `landsat9_oli_tirs` | Landsat 8/9 (`L1`, `L2_SR`, `L2_ST`) | USGS Collection 2 on AWS S3 (`usgs-landsat`, `us-west-2`); COGs | AWS credentials, **requester-pays** | 30 m multispectral + thermal; confirm AWS charges with user first |
| Other `open_data.usgs.landsat*` | Landsat 1–7 archives | USGS on AWS | Provider/AWS credentials | Verify mission bands, gaps, and calibration live |
| `open_data.asf.ers_sar` & `open_data.asf.*` | Historical ERS-1/ERS-2 (1991–2011) & other ASF SAR | Alaska Satellite Facility | NASA Earthdata Login | Discover slugs live; not a Sentinel-1 substitute |

## Limited-Coverage Credentials-Free Commercial Samples

These public datasets require no provider credentials, but cover curated, opportunistic, or time-limited acquisitions rather than global systematic time series. Use them when the user asks for that mission/provider and a live query confirms AOI/time coverage; never pick them as generic defaults:

- `open_data.capella.sar` — Capella X-band SAR (`CPHD`, `CSI`, `GEC`, `GEO`, `SICD`, `SIDD`, `SLC`)
- `open_data.iceye.sar` — ICEYE SAR (`SAR`)
- `open_data.planet.tanager` — Planet Tanager-1 hyperspectral sample (`hyperspectral`)
- `open_data.satellogic.earth_view` — Satellogic 1 m optical tiles, Jul–Dec 2022 sample (`L1`)
- `open_data.umbra.sar` — Umbra high-resolution X-band SAR (`SAR`)
- `open_data.wyvern.dragonette` — Wyvern Dragonette L2A hyperspectral (`standard`, `extended`)

## Ranking Criteria & Communication

Rank candidates by scientific fit first (modality, resolution, history/revisit, bands/QA), then access friction (cloud-native format, unsigned vs. authenticated vs. requester-pays). Never sacrifice scientific fit for credentials-free convenience, and never require provider accounts when public AWS Sentinel-2 L2A or Sentinel-1 GRD satisfies the request.

Before authoring, report the selected dataset/collection, why it fits, where payload bytes live, authentication or requester-pays implications, what live sample was verified, and key resolution/coverage limits (for example, Sentinel-2 shows a 3×3 km neighborhood around a house, not fine roof detail).
