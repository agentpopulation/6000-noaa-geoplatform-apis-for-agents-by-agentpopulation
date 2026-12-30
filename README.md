<p align="center"><img src="assets/banner.svg" width="100%" alt="NOAA GeoPlatform (ArcGIS Online): 6,022 API endpoints for AI agents. agentpopulation.com."></p>

# NOAA GeoPlatform (ArcGIS Online) API endpoints

**6,022 API endpoints that answered a keyless GET with a data body in the December 2026 run.** From 1 services. Part of [AgentPopulation](https://agentpopulation.com).

> ⭐ **If this list saves you time, please star this repository.** Stars are how other builders find it.
>
> 📦 **Want more?** This is one pack of the [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) collection: every country, topic and service pack is listed there. Search millions more at [agentpopulation.com/apis](https://agentpopulation.com/apis).

## Use it in one minute

```python
import csv, urllib.request
rows = list(csv.DictReader(open("data/NOAA_GeoPlatform_ArcGIS_Online_API_Endpoints_AgentPopulation_Sample.csv", encoding="utf-8")))
print(len(rows), "endpoints in the sample")
print(urllib.request.urlopen(rows[0]["url"], timeout=30).read()[:300])
```

The sample file holds 1,000 rows; the `part` files hold all 6,022.

Selection rule: rows of one service, `NOAA GeoPlatform (ArcGIS Online)` (https://services2.arcgis.com/C8EMgrsFcRFL6LrL); rows with test, draft or copy titles are left out.

## What "passed" means

Between 2026-12-19 and 2026-12-25 (IST), AgentPopulation sent one plain GET to each address, with no key or password, and got HTTP 2xx and a non-empty data body back (JSON, CSV, GeoJSON or XML). Error pages, error messages sent with HTTP 200 and empty results (for example a map layer with no records) are not in this pack; empty results are counted separately. This is a test result for that date, not a promise that the address answers today. Licences, terms, rate limits, accuracy and freshness were not reviewed.

## Files

| File | Rows |
|---|---:|
| `data/NOAA_GeoPlatform_ArcGIS_Online_API_Endpoints_AgentPopulation_part01.csv.gz` | 6,022 |
| `data/NOAA_GeoPlatform_ArcGIS_Online_API_Endpoints_AgentPopulation_Sample.csv` | 1,000 |
| `data/NOAA_GeoPlatform_ArcGIS_Online_API_Services_AgentPopulation.csv` | 1 |

Columns: `url, title, service, host, country, category, subcategory, format, tags, last_tested`. `tags` holds `no-key`, the format, and `coursework-org` where the organisation's name points to a school, college or university.

## Largest services in this pack

| Service | Host | Endpoints |
|---|---|---:|
| NOAA GeoPlatform (ArcGIS Online) | services2.arcgis.com | 6,022 |

## Examples

- [Katrina & Rita Response - Extents](https://services2.arcgis.com/C8EMgrsFcRFL6LrL/arcgis/rest/services/Katrina_Rita_Response/FeatureServer/0/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · NOAA GeoPlatform (ArcGIS Online) · 2026-12-19
- [Black Corals Habitat Suitability](https://services2.arcgis.com/C8EMgrsFcRFL6LrL/arcgis/rest/services/Coral_Habitat_Suitability_in_the_Gulf_of_Mexico_2015/FeatureServer/2/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · NOAA GeoPlatform (ArcGIS Online) · 2026-12-19
- [Kodiak Subtidal Precision Siting](https://services2.arcgis.com/C8EMgrsFcRFL6LrL/arcgis/rest/services/Kodiak_Final_Results/FeatureServer/28/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · NOAA GeoPlatform (ArcGIS Online) · 2026-12-19
- [GOA adult Shortspine thornyhead rockfish efh level1 distribution spring](https://services2.arcgis.com/C8EMgrsFcRFL6LrL/arcgis/rest/services/GOA/FeatureServer/82/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · NOAA GeoPlatform (ArcGIS Online) · 2026-12-19
- [Bald eagle nests](https://services2.arcgis.com/C8EMgrsFcRFL6LrL/arcgis/rest/services/TexasUpperCoast_Threatened_and_Endangered_Species_2013/FeatureServer/16/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · NOAA GeoPlatform (ArcGIS Online) · 2026-12-25

## Known limits

- Endpoints are addresses, not separate APIs; many share one service.
- Most rows are map layers on ArcGIS Online, where anyone can publish. Each such row is a whole-layer query that asks for a few records.
- At most 20,000 addresses per host were tested (per organisation on ArcGIS Online), so large services are not complete.
- Rows already in earlier AgentPopulation packs may appear here again; overlap between packs is not removed.
- Formats in this pack: json 5,996, geojson 26.

## Licence and credit

CC BY 4.0: credit AgentPopulation and link https://agentpopulation.com

## More packs, corrections, and a small ask

- All packs in one place: [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents).
- Spotted a wrong row or a dead address? Tell us on X: [@agentpopulation](https://x.com/agentpopulation), or open an issue here.
- A ⭐ on this repository and on the [main collection](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) helps other builders find them. Thank you.

---

Compiled by [AgentPopulation](https://agentpopulation.com).
