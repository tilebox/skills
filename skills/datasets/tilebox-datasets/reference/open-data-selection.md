# Open-Data Dataset Selection

Use this reference when the user asks for an Earth observation product without naming a dataset. Always verify candidate slugs, collections, fields, asset keys, and AOI/time coverage against the live Tilebox catalog (`tilebox dataset list --json`, `tilebox dataset get <slug> --json`, plus a small sample query).

## Target-Product Matrix

| Target product | Default | Alternatives | Switch to alternative when | Avoid default when |
| --- | --- | --- | --- | --- |
| Cloud-free optical timelapse, mosaic, RGB, or false color | `open_data.aws_earth.sentinel2` `L2A` | `open_data.planetary_computer.landsat` `L2`; `open_data.copernicus.sentinel2_msi` | Pre-2015 history, 30 m continuity, or explicit Copernicus SAFE layout is needed | Sub-10 m object/building detail is needed or clouds block all acquisitions |
| NDVI / vegetation-index time series | `open_data.aws_earth.sentinel2` `L2A` | `open_data.planetary_computer.landsat` `L2`; `open_data.planetary_computer.modis` `vegetation-indices-250m`; `open_data.jrc.fpar` | Multi-decade history, coarse regional/continental monitoring (250–500 m), or precomputed FPAR/VI fits better | Target variable cannot be derived from surface reflectance |
| Crop, forest, land-cover, burn-scar, or surface change | `open_data.aws_earth.sentinel2` `L2A` | `open_data.planetary_computer.landsat` `L2`; Sentinel-1 SAR as complement | Longer baseline or cloud-penetrating structure/moisture evidence matters | Request is for active fire, deformation, or cloudy flood mapping |
| Multi-decade optical & thermal record | `open_data.planetary_computer.landsat` `L2` (or `L1`) | `open_data.usgs.landsat*` (requester-pays); `open_data.aws_earth.sentinel2` `L2A` for 2015+ | Explicit USGS AWS S3 layout is needed, or recent 10–20 m detail matters more than archive depth | User needs 10 m resolution |
| Flood or open-water extent under clouds | `open_data.aws_earth.sentinel1` `GRD` | Sentinel-2 / Landsat for clear-sky context | Clear optical imagery exists and is sufficient | Unvalidated backscatter thresholds ignore terrain/urban/wind confounders |
| Surface deformation / interferometry (InSAR) | SLC collection in `open_data.copernicus.sentinel1_sar` | Historical `open_data.asf.*` SAR archives | Historical mission coverage is required | Only GRD amplitude is available (no phase) |
| Ship or maritime detection | `open_data.aws_earth.sentinel1` `GRD` (verify target size vs. resolution) | Optical imagery; `open_data.asf.*` | Target size, sea state, period, or detector requires another sensor | GRD pixels cannot resolve the target vessel class |
| Land surface temperature / urban heat / active fire | `open_data.planetary_computer.landsat` `L2` (30–100 m thermal) or `open_data.planetary_computer.modis` `surface-temperature-daily-1km` | `open_data.copernicus.sentinel3_slstr` (FRP, LST, WST) | Active fire radiative power (FRP) or SLSTR daily thermal is required | User meant post-fire burn scar rather than thermal/active heat |
| Ocean/land color or water quality | Relevant `open_data.copernicus.sentinel3_olci` collection (inspect live) | Sentinel-2 `L2A` for small inland/coastal sites | Higher spatial detail outweighs OLCI spectral/revisit properties | Requested constituent cannot be estimated from reflectance |
| Atmospheric composition / trace gases | `open_data.planetary_computer.sentinel_5p_l2_enums` (`NO2`, `CH4`, `O3`, `CO`, `SO2`, `HCHO`, `CLOUD`, `AER_AI`, +4 more) | `open_data.copernicus.sentinel5p_tropomi` | Specific Copernicus NRTI/RPRO stream or product is required | User expects local surface concentrations |

## Verified Open-Data Catalog

Tilebox indexes metadata and asset locations; the payload provider hosts the bytes.

| Dataset slug | Mission / live collections | Payload provider & format | Source access | Notes |
| --- | --- | --- | --- | --- |
| `open_data.aws_earth.sentinel2` | Sentinel-2 MSI (`L2A`, 2015–present) | Element 84 AWS Earth Search; COGs (S3 + HTTPS) | Public unsigned | Default optical source; no AWS credentials |
| `open_data.aws_earth.sentinel1` | Sentinel-1 SAR (`GRD`, 2014–present) | Element 84 AWS Earth Search; polarization COGs + SAFE metadata (S3 + HTTPS) | Public unsigned | Default SAR amplitude source; GRD only (no SLC phase) |
| `open_data.planetary_computer.landsat` | Landsat Collection 2 (`L1`, `L2`, 1972–present) | Microsoft Planetary Computer (Azure); COGs | Public (auto-signed SAS via `storage.assets`) | Default multi-decade optical/thermal source; no requester-pays billing |
| `open_data.planetary_computer.modis` | MODIS Land (`vegetation-indices-250m`, `surface-reflectance-500m`, `surface-temperature-daily-1km`, 2000–present) | Microsoft Planetary Computer (Azure); COGs & HDF4 | Public (auto-signed SAS via `storage.assets`) | Coarse regional/global vegetation, reflectance, and daily LST |
| `open_data.planetary_computer.sentinel_5p_l2_enums` | Sentinel-5P L2 (`NO2`, `CH4`, `O3`, `CO`, `SO2`, `HCHO`, `CLOUD`, `AER_AI`, +4 more, 2018–present) | Microsoft Planetary Computer (Azure); NetCDF | Public (auto-signed SAS via `storage.assets`) | Default credentials-free atmospheric columns (~5 km) |
| `open_data.jrc.fpar` | JRC FPAR (`MODIS`, `VIIRS`, 2000–2025) | Public HTTPS; 500 m COGs | Public unsigned | Precomputed global vegetation FPAR time series |
| `open_data.copernicus.sentinel2_msi` | Sentinel-2 MSI archive | Copernicus Data Space; SAFE/JP2 | Copernicus account + S3 keys | Use only when Copernicus archive/layout is explicitly needed |
| `open_data.copernicus.sentinel1_sar` | Sentinel-1 (`GRD`, `SLC`, `OCN`, `RAW`, some COGs) | Copernicus Data Space | Copernicus account + S3 keys | Legacy for GRD; required for Sentinel-1 SLC/InSAR |
| `open_data.copernicus.sentinel3_*` | Sentinel-3 (`olci`, `slstr`, `sral`, `synergy`) | Copernicus Data Space; NetCDF | Copernicus account + S3 keys | Thermal/fire (SLSTR), color (OLCI), altimetry (SRAL), combined (SYNERGY) |
| `open_data.copernicus.sentinel5p_tropomi` | Sentinel-5P TROPOMI | Copernicus Data Space; NetCDF | Copernicus account + S3 keys | Use MPC `sentinel_5p_l2_enums` unless a specific CDSE stream is required |
| `open_data.copernicus.sentinel6_*` | Sentinel-6 (`amr`, `p4`) | Copernicus Data Space; NetCDF | Copernicus account + S3 keys | Passive microwave (AMR) and radar altimetry (Poseidon-4) |
| `open_data.copernicus.landsat8_oli_tirs` | Landsat-8 OLI/TIRS (2013–2024) | Copernicus Data Space; COGs | Copernicus account + S3 keys | Prefer MPC Landsat unless CDSE is specifically needed |
| `open_data.usgs.landsat*` | Landsat 1–9 (`L1`, `L2_SR`, `L2_ST`) | USGS Collection 2 on AWS S3 (`usgs-landsat`, `us-west-2`); COGs | AWS credentials, **requester-pays** | Prefer `open_data.planetary_computer.landsat` to avoid requester-pays; confirm AWS charges first if using USGS |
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
