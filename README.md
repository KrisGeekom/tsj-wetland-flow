# TSJ WETLAND FLOW — England
Independent public API and agent skill for point-and-radius analysis of selected mapped wetland habitats in England. Free pilot, no API key. This is a mapped habitat screening service, not a soil-moisture sensor or flood risk product.

## API
Base URL: https://tsj-wetland-flow.19christof71.workers.dev

| Method | Endpoint | Function |
|---|---|---|
| GET | / | Service information |
| GET | /health | Bridge status |
| GET | /stats | Aggregate submission and completion counts |
| POST | /jobs | Submit WGS84 lat, lon, radius_m (100–2000 m) |
| GET | /jobs/{id} | Retrieve status and completed result |

- [Agent Skill](tsj-wetland-flow/SKILL.md)
- [OpenAPI specification](openapi.json)
- [Health](https://tsj-wetland-flow.19christof71.workers.dev/health)
- [Stats](https://tsj-wetland-flow.19christof71.workers.dev/stats)

## Example — command line
Submit only when an analysis is needed; this consumes one shared daily pilot slot.

```sh
curl -X POST 'https://tsj-wetland-flow.19christof71.workers.dev/jobs' \
  -H 'Content-Type: application/json' \
  -d '{"lat":52.65,"lon":1.55,"radius_m":1000}'
```

HTTP 202 returns a job ID. Wait at least 20 seconds before GET /jobs/{id}, using that ID in place of {id}. The ID is a bearer capability: do not publish it. If a POST response is lost, do not resubmit automatically. Job expiry: 24 hours.

## Verified example (historical demonstration, not a live result)
Norfolk, 52.65 N, 1.55 E, 1000 m; analysis completed 2026-12-20 15:53:58 UTC.

| Metric | Value |
|---|---:|
| Full circular analysis area | 314.1277 ha |
| Mapped wetland area (union) | 72.4669 ha |
| Mapped share | 23.0693% |
| Intersecting / candidate polygons | 17 / 26 |
| CFPGM (coastal and floodplain grazing marsh) | 70.5094 ha |
| LFENS (lowland fens) | 1.9575 ha |

Point itself does not intersect the selected mapped habitats. Data revision: 2026-10-21 17:54:39 UTC; schema revision: 2026-10-22 14:14:46 UTC; source version Sept_26. Observation is retrieval time, not field-survey time. Fetch a new result for current source data.

## Scope, privacy and limits
England source only, rough bounding rectangle rather than an England boundary check. Nine selected main habitat classes; full clipped portions of mixed polygons included; classes overlap. Approximate EPSG:27700 grid areas and 256-edge circular buffer. Entire circle denominator, including areas outside England. A lack of mapped overlap does not prove dry ground. Not real-time moisture, flood, ownership or planning evidence.

50 accepted jobs per UTC day, maximum 10 queued/active; one analysis at a time. May be temporarily offline. Results expire after 24 hours; records are deleted after 48 hours on the next bridge poll and may remain longer if offline. Aggregate counts are retained and include operator tests. Do not submit sensitive locations. No account, payments or API key. Do not bypass access restrictions if your client is blocked.

Source: Natural England, [Priority Habitats Inventory (England)](https://www.data.gov.uk/dataset/4b6ddab7-6c0f-4407-946e-d6499f19fcde/priority-habitats-inventory-england). [OGL v3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/); [dataset-specific metadata](https://www.arcgis.com/sharing/rest/content/items/39403df11c8044d998772db5b54ad86c/info/metadata/metadata.xml?format=default&output=html).

© Natural England copyright. Contains Ordnance Survey data © Crown copyright and database right 2024. © Cumbria Biodiversity Data Centre on behalf of the Cumbria Wildlife Trust (CC BY 4.0).

No official endorsement. Retain returned attribution and metadata when using results.
