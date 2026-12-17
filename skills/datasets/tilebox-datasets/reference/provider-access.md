# Source Provider Payload Access

Use this reference after selecting a Tilebox open-data dataset to guide source-byte access and user account setup. Use Tilebox as the discovery mirror; do not make redundant searches against Earth Search STAC or ASF Vertex.

For all authenticated providers: never ask the user to paste credentials into chat; store them in local environment variables or Tilebox cluster secrets (`tilebox variable` via `tilebox-workflow-releases` → `reference/environments.md`); and validate with one minimal read before fanout.

## Element 84 AWS Earth Search (Public Unsigned)

Applies to `open_data.aws_earth.sentinel2` (`L2A`) and `open_data.aws_earth.sentinel1` (`GRD`).

- **Access:** Public unsigned S3 and HTTPS COG assets in AWS (not requester-pays; no AWS credentials needed).
- **Authoritative links:** [AWS Sentinel-2 COGs](https://registry.opendata.aws/sentinel-2-l2a-cogs/), [AWS Sentinel-1](https://registry.opendata.aws/sentinel-1/), [Element 84 Earth Search](https://github.com/Element84/earth-search).
- **Read pattern:** Decode one scalar datapoint with `AssetCollection.from_datapoint(datapoint)` and open via `storage.assets.open_geotiff(asset)` (use `context.aio.storage` inside async tasks or `tilebox.storage.aio.Client()` outside workflows):

```python
from tilebox.datasets.assets import AssetCollection
from tilebox.storage.aio import Client
from tilebox.storage.geotiff import window_from_bounds

assets = AssetCollection.from_datapoint(datapoint)
storage = Client()  # or context.aio.storage inside a Task
geotiff = await storage.assets.open_geotiff(assets["red"])
window = window_from_bounds(geotiff, bounds, crs="EPSG:4326", require_fully_contained=True)
tile = await geotiff.read(window=window)
```

- **CLI sanity check:** `aws s3 ls --no-sign-request s3://e84-earth-search-sentinel-data/ --region us-west-2`
- Do not add AWS credentials to these workflows; `tilebox-storage` configures unsigned access automatically when locations carry no auth reference.

## Microsoft Planetary Computer (Auto-Signed Public Azure)

Applies to `open_data.planetary_computer.landsat`, `open_data.planetary_computer.modis`, and `open_data.planetary_computer.sentinel_5p_l2_enums`.

- **Access:** Public Azure Blob Storage requiring short-lived Planetary Computer SAS tokens, no external account or requester-pays billing.
- **Read pattern:** Decode datapoints with `AssetCollection.from_datapoint(datapoint)` and read via `storage.assets` (`open_geotiff`, `read_bytes`, `download`). `tilebox-storage` reads the dataset's STAC `signed_url` authentication metadata, fetches container-scoped SAS tokens automatically, caches them across assets in the same container, and refreshes them before expiry. Do not write manual Planetary Computer signing code.
- **Format note:** COGs (Landsat, MODIS COGs) stream directly via `storage.assets.open_geotiff()`; NetCDF/HDF4 files (Sentinel-5P, MODIS HDF4) require `storage.assets.download()` to a local file before opening with `xarray` or GDAL.

## USGS Landsat On AWS (Requester-Pays)

Applies to `open_data.usgs.landsat*` (especially Landsat 8/9 `L2_SR` and `L2_ST`).

- **Access:** AWS S3 bucket `usgs-landsat` in `us-west-2`, **requester-pays**. Confirm the user accepts potential AWS request/transfer charges before accessing bytes.
- **Authoritative links:** [USGS Commercial Cloud Access](https://www.usgs.gov/landsat-missions/landsat-commercial-cloud-data-access), [AWS Requester Pays](https://docs.aws.amazon.com/AmazonS3/latest/userguide/RequesterPaysBuckets.html), [AWS CLI configuration](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-files.html).
- **Setup:** Configure an AWS profile, environment credentials, or workload identity targeting `us-west-2` with requester-pays enabled.
- **CLI sanity check:** `aws s3 ls s3://usgs-landsat/collection02/ --region us-west-2 --request-payer requester`
- **Legacy client note:** For unmigrated Landsat datapoints that lack canonical `Assets`, `USGSLandsatStorageClient` uses the standard AWS credential chain with `request_payer=True`.

## Copernicus Data Space (Authenticated S3)

Applies to `open_data.copernicus.*` (use only when Sentinel-1 SLC/OCN/RAW, Sentinel-2 SAFE/JP2, Sentinel-3, or Sentinel-5P is needed; prefer `open_data.aws_earth.sentinel1` for GRD and `open_data.aws_earth.sentinel2` for L2A COGs).

- **Access:** Separate Copernicus Data Space account and generated S3 access/secret keys.
- **Authoritative links:** [Registration](https://documentation.dataspace.copernicus.eu/Registration.html), [S3 API docs](https://documentation.dataspace.copernicus.eu/APIs/S3.html), [S3 credentials manager](https://eodata-s3keysmanager.dataspace.copernicus.eu/panel/s3-credentials).
- **Legacy exception:** While legacy `open_data.copernicus.*` datasets are not yet `AssetCollection`-compatible, use the deprecated `CopernicusStorageClient` reading explicitly named environment variables (never hardcode keys):

```python
import os
from pathlib import Path
from tilebox.storage import CopernicusStorageClient

storage = CopernicusStorageClient(
    access_key=os.environ["COPERNICUS_ACCESS_KEY"],
    secret_access_key=os.environ["COPERNICUS_SECRET_ACCESS_KEY"],
    cache_directory=Path("./data"),
)
storage.download(datapoint, show_progress=True)
```

## Alaska Satellite Facility (NASA Earthdata Login)

Applies to `open_data.asf.*` (such as historical `open_data.asf.ers_sar`).

- **Access:** NASA Earthdata Login account.
- **Authoritative links:** [Earthdata Login overview](https://www.earthdata.nasa.gov/data/earthdata-login), [Registration](https://urs.earthdata.nasa.gov/users/new), [ASF programmatic auth](https://docs.asf.alaska.edu/asf_search/basics/).
- **Legacy exception:** For unmigrated ASF datasets, `ASFStorageClient(user=os.environ["EARTHDATA_USERNAME"], password=os.environ["EARTHDATA_PASSWORD"], cache_directory=Path("./data"))` downloads granules.
