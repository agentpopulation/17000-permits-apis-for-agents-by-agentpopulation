<p align="center"><img src="assets/banner.svg" width="100%" alt="Permits and inspections: 17,111 API endpoints for AI agents. agentpopulation.com."></p>

# Permits and inspections API endpoints

**17,111 API endpoints that answered a keyless GET with a data body in the December 2026 run.** From 3,042 services. Part of [AgentPopulation](https://agentpopulation.com).

> ⭐ **If this list saves you time, please star this repository.** Stars are how other builders find it.
>
> 📦 **Want more?** This is one pack of the [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) collection: every country, topic and service pack is listed there. Search millions more at [agentpopulation.com/apis](https://agentpopulation.com/apis).

## Use it in one minute

```python
import csv, urllib.request
rows = list(csv.DictReader(open("data/Permits_and_inspections_API_Endpoints_AgentPopulation_Sample.csv", encoding="utf-8")))
print(len(rows), "endpoints in the sample")
print(urllib.request.urlopen(rows[0]["url"], timeout=30).read()[:300])
```

The sample file holds 1,000 rows; the `part` files hold all 17,111.

Selection rule: rows whose title contains one of these words: `permit, permits, inspection, inspections`; rows of organisations tagged `coursework-org` and rows with test, draft or copy titles are left out.

## What "passed" means

Between 2026-12-16 and 2026-12-26 (IST), AgentPopulation sent one plain GET to each address, with no key or password, and got HTTP 2xx and a non-empty data body back (JSON, CSV, GeoJSON or XML). Error pages, error messages sent with HTTP 200 and empty results (for example a map layer with no records) are not in this pack; empty results are counted separately. This is a test result for that date, not a promise that the address answers today. Licences, terms, rate limits, accuracy and freshness were not reviewed.

## Files

| File | Rows |
|---|---:|
| `data/Permits_and_inspections_API_Endpoints_AgentPopulation_part01.csv.gz` | 17,111 |
| `data/Permits_and_inspections_API_Endpoints_AgentPopulation_Sample.csv` | 1,000 |
| `data/Permits_and_inspections_API_Services_AgentPopulation.csv` | 3,042 |

Columns: `url, title, service, host, country, category, subcategory, format, tags, last_tested`. `tags` holds `no-key`, the format, and `coursework-org` where the organisation's name points to a school, college or university.

## Largest services in this pack

| Service | Host | Endpoints |
|---|---|---:|
| maps.cityofdubuque.org | maps.cityofdubuque.org | 459 |
| maps2.dcgis.dc.gov | maps2.dcgis.dc.gov | 361 |
| data.cityofnewyork.us | data.cityofnewyork.us | 355 |
| data.montgomerycountymd.gov | data.montgomerycountymd.gov | 184 |
| data.sf.gov | data.sf.gov | 167 |
| maps.casperwy.gov | maps.casperwy.gov | 161 |
| gis.erie.gov | gis.erie.gov | 155 |
| geoweb.sfwmd.gov | geoweb.sfwmd.gov | 117 |
| data.lacity.org | data.lacity.org | 114 |
| maps.oda.oregon.gov | maps.oda.oregon.gov | 112 |

## Examples

- [Residential, Commercial and Site Road Permits (May 2023 to Present)](https://data.princegeorgescountymd.gov/resource/245r-4wz8.json?$limit=5) · data.princegeorgescountymd.gov · 2026-12-16
- [Wmburg Inspections Dmantovani](https://services1.arcgis.com/7CPYy0u5Z9IAJ2OG/arcgis/rest/services/Wmburg_Inspections_Dmantovani/FeatureServer/0/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · William & Mary (ArcGIS Online) · 2026-12-17
- [PCT Inspection Points 2022](https://services6.arcgis.com/ReOe1AuksRwlsmNB/arcgis/rest/services/PCT_Inspection_Points_070720922/FeatureServer/5/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Hoonah Indian Association (ArcGIS Online) · 2026-12-20
- [TRAKiT/Trakit\_Data / Permits](https://mapviewer.lynchburgva.gov/ArcGIS/rest/services/TRAKiT/Trakit_Data/MapServer/6/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · mapviewer.lynchburgva.gov · 2026-12-24
- [Regulation\_ApplicationPermits/EnvironmentalResourcePermits\_RegPermitting / Appro](https://geoweb.sfwmd.gov/agsext1/rest/services/Regulation_ApplicationPermits/EnvironmentalResourcePermits_RegPermitting/MapServer/8/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · geoweb.sfwmd.gov · 2026-12-25

## Known limits

- Endpoints are addresses, not separate APIs; many share one service.
- Most rows are map layers on ArcGIS Online, where anyone can publish. Each such row is a whole-layer query that asks for a few records.
- At most 20,000 addresses per host were tested (per organisation on ArcGIS Online), so large services are not complete.
- Rows already in earlier AgentPopulation packs may appear here again; overlap between packs is not removed.
- Formats in this pack: json 16,082, xml 489, csv 374, geojson 166.

## Licence and credit

CC BY 4.0: credit AgentPopulation and link https://agentpopulation.com

## More packs, corrections, and a small ask

- All packs in one place: [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents).
- Spotted a wrong row or a dead address? Tell us on X: [@agentpopulation](https://x.com/agentpopulation), or open an issue here.
- A ⭐ on this repository and on the [main collection](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) helps other builders find them. Thank you.

---

Compiled by [AgentPopulation](https://agentpopulation.com).
