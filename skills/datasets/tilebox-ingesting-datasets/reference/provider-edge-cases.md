# Provider Edge Cases

Approved reusable rules for specific source conditions observed in real catalogs. Apply them only when discovery establishes equivalent source evidence; never copy provider branches blindly across unrelated converters.

## Earth Search Sentinel-2: Legacy Band Arrays And Location Priority

- **Merge legacy `eo:bands` and `raster:bands` by index:** Normalize both to STAC 1.1 Band fields, require compatible lengths, preserve physical source order (`visual` stays `B04`, `B03`, `B02` = R, G, B), and reject conflicts unless the recipe defines precedence.
- **Mirror source location priority:** Preserve primary vs. alternate order declared by the source (Earth Search publishes HTTPS primary, S3 alternate). Do not force HTTPS-first everywhere or synthesize alternates with lossy string replacement.
- **Retain provenance Links, drop navigation noise:** Keep item, service, license, and documentation Links; treat `self`, `parent`, `collection`, and `root` as resolution context unless consumers need them.
- **Queryables:** Keep queryables narrow (e.g., stable lookup IDs and common quality metrics like `stac_id`, `platform`, `cloud_cover`, `nodata_pixel_percentage`).

## Optical And Hyperspectral Edge Cases

- **Satellogic (`proj:epsg` numeric strings):** Some records emit `"32610"` instead of `32610`. A source/version-scoped repair may normalize wholly numeric strings to `EPSG:32610` and reject non-numeric strings (test numeric, numeric-string, and invalid cases). Generate S3 alternates only from canonical AWS URLs exposing exact bucket, region, and key losslessly.
- **Wyvern Dragonette (hyperspectral bands, download-only COGs, overlapping collections):**
  - Merge aligned legacy EO/Raster arrays across all 31 bands in order; missing EO common names are valid (never invent one).
  - Repair malformed `roles: "metadata"` → `roles: ["metadata"]` only under the verified source condition; never iterate a string into characters.
  - Custom domains (`wyvern-data.com`) do not prove S3/GCS buckets. If a COG HTTPS route does not support byte ranges, keep the COG media type, report it as download-only, and warn that `storage.assets.open_geotiff()` windowed reads will fail. Never synthesize an unverified bucket URI.
  - When source trees overlap (e.g., *By Year*, *By Application*, *By Spectral Range*), ingest each product once into product-oriented collections (`Standard VNIR`, `Extended VNIR`, `Surface Reflectance`) and preserve application tags as a repeated field. Never create "By Year" collections (Tilebox indexes time).
- **Tanager (mixed STAC 1.0 + unified `bands`, HDF5 container bands):** Use valid unified `bands` directly even when core declares STAC 1.0. For HDF5 assets with hundreds of Band objects, preserve every difference and order; stop and ask if `Band.name` omits an internal subdataset path needed by consumers. Canonical `storage.googleapis.com/<bucket>/<key>` URLs without query parameters may gain exact `gs://<bucket>/<key>` alternates. Do not infer schema types from null-only samples.

## SAR And Altimetry Edge Cases

- **Umbra (empty Asset hrefs):** Tilebox requires a concrete primary location. Reject empty hrefs unless Links or an authoritative provider path contract establishes the path (source/version-scoped, fixture-backed). Never probe storage/HTTP inside a converter; offer a bounded discovery probe only with permission. Use `application/vnd.cphd` for CPHD rather than `application/octet-stream`.
- **Capella (cross-directory Assets):** Thumbnails/previews may sit in a sibling `GEO` directory while data lives in `SLC`, `GEC`, `SICD`, `SIDD`, or `CPHD`. Preserve each concrete href; never force one shared leaf directory.
- **SAR scope & vocabularies:** Validate closed SAR values (such as polarization) against the current protobuf; keep instrument mode and Product type open where the spec is open; preserve Item, Asset, and Band scope as published.
- **Altimetry is not SAR:** Sentinel-3/Sentinel-6 altimetry may legitimately carry C- and Ku-band frequencies in `Band.sar` (including unnamed bands); preserve order and metadata, and never relabel `altm:*` fields as SAR.

## Authenticated Assets (Copernicus Data Space)

- **Universal policy:** Preserve `auth:schemes` and each location's exact `auth:refs` via the STAC Authentication extension (Storage describes the service; Authentication describes access). Never persist credentials or signed URLs. If a provider flow cannot be represented losslessly, warn and ask.
- **CDSE Sentinel-2 L2A layouts:** One Item can mix three layouts (`s3://eodata/...` primary with `auth:refs=[s3]` + OData `Nodes(...)/$value` alternate with `auth:refs=[oidc]`; archive with OData `Products(...)/$value` primary only; thumbnail with public HTTPS primary + authenticated S3 alternate). Model each location independently and never synthesize OData `Nodes(...)` / `Products(...)` URLs from S3 prefixes.
