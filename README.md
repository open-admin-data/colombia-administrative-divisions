# Colombia Administrative Divisions / Colombia



## Overview

| Item | Details |
|------|---------|
| Department | 33 |
| Municipality | 1,122 |
| Coordinates | ✅ Included (all levels) |
| Formats | JSON, NDJSON, CSV |
| License | CC-BY-4.0 |
| Last Updated | 2026-09-08 |
| Website | [openadmindata.org/co](https://openadmindata.org/co/) |
| API | [openadmindata.org/api/co](https://openadmindata.org/api/co/) |
| Flag | [PNG](https://onlygames.me/flags-png/co/) · [CDN](https://www.freeflags.org/cdn/) · [CSS](https://www.freeflags.org/css/) · [Collections](https://www.freeflags.org/collections/) |
| National Anthem | [🎵 Listen & Download Colombia National Anthem MP3](https://onlygames.me/national-anthems/co/) |
| Statistics | [GDP](https://nationdata.org/gdp/country/col) · [Population](https://nationdata.org/population/country/col) — via [NationData.org](https://nationdata.org) |

## Browse by Department

| # | Department | Municipalitys | Link |
|---|----|----|------|
| 1 | Amazonas | 11 | [Browse](divisions/amazonas-co91/) |
| 2 | Antioquia | 125 | [Browse](divisions/antioquia-co05/) |
| 3 | Arauca | 7 | [Browse](divisions/arauca-co81/) |
| 4 | Archipiélago de San Andrés, Providencia y Santa Catalina (Archipielago de San Andres, Providencia y Santa Catalina) | 2 | [Browse](divisions/archipielago-de-san-andres-providencia-y-santa-catalina-co88/) |
| 5 | Atlántico (Atlantico) | 23 | [Browse](divisions/atlantico-co08/) |
| 6 | Bogotá, D.C. (Bogota, D.C.) | 1 | [Browse](divisions/bogota-d-c-co11/) |
| 7 | Bolívar (Bolivar) | 46 | [Browse](divisions/bolivar-co13/) |
| 8 | Boyacá (Boyaca) | 123 | [Browse](divisions/boyaca-co15/) |
| 9 | Caldas | 27 | [Browse](divisions/caldas-co17/) |
| 10 | Caquetá (Caqueta) | 16 | [Browse](divisions/caqueta-co18/) |
| 11 | Casanare | 19 | [Browse](divisions/casanare-co85/) |
| 12 | Cauca | 42 | [Browse](divisions/cauca-co19/) |
| 13 | Cesar | 25 | [Browse](divisions/cesar-co20/) |
| 14 | Chocó (Choco) | 30 | [Browse](divisions/choco-co27/) |
| 15 | Córdoba (Cordoba) | 30 | [Browse](divisions/cordoba-co23/) |
| 16 | Cundinamarca | 116 | [Browse](divisions/cundinamarca-co25/) |
| 17 | Guainía (Guainia) | 9 | [Browse](divisions/guainia-co94/) |
| 18 | Guaviare | 4 | [Browse](divisions/guaviare-co95/) |
| 19 | Huila | 37 | [Browse](divisions/huila-co41/) |
| 20 | La Guajira | 15 | [Browse](divisions/la-guajira-co44/) |
| 21 | Magdalena | 30 | [Browse](divisions/magdalena-co47/) |
| 22 | Meta | 29 | [Browse](divisions/meta-co50/) |
| 23 | Nariño (Narino) | 64 | [Browse](divisions/narino-co52/) |
| 24 | Norte de Santander | 40 | [Browse](divisions/norte-de-santander-co54/) |
| 25 | Putumayo | 13 | [Browse](divisions/putumayo-co86/) |
| 26 | Quindio | 12 | [Browse](divisions/quindio-co63/) |
| 27 | Risaralda | 14 | [Browse](divisions/risaralda-co66/) |
| 28 | Santander | 87 | [Browse](divisions/santander-co68/) |
| 29 | Sucre | 26 | [Browse](divisions/sucre-co70/) |
| 30 | Tolima | 47 | [Browse](divisions/tolima-co73/) |
| 31 | Valle del Cauca | 42 | [Browse](divisions/valle-del-cauca-co76/) |
| 32 | Vaupés (Vaupes) | 6 | [Browse](divisions/vaupes-co97/) |
| 33 | Vichada | 4 | [Browse](divisions/vichada-co99/) |

## Data Files

| File | Format | Description |
|------|--------|-------------|
| [all-department.json](data/all-department.json) | JSON | All 33 department records |
| [all-municipality.json](data/all-municipality.json) | JSON | All 1,122 municipality records |
| [all-flat.json](data/all-flat.json) | JSON | Levels 1-1 flat array |
| [all-flat.ndjson](data/all-flat.ndjson) | NDJSON | Streaming format |
| [all-flat.csv](data/all-flat.csv) | CSV | Spreadsheet format |
| [hierarchy.json](data/hierarchy.json) | JSON | Nested tree |
| [schema.json](data/schema.json) | JSON Schema | Data schema |

## Quick Start

### Python

```python
import json

with open("data/all-department.json", "r", encoding="utf-8") as f:
    data = json.load(f)

for r in data:
    print(f"{r['name']['local']} ({r['name']['en']}) — {r['children_count']['municipality']} municipalitys")
```

### JavaScript

```javascript
import { readFileSync } from "fs";

const data = JSON.parse(readFileSync("data/all-department.json", "utf-8"));
console.log(`Total: ${data.length} departments`);
```

## Schema

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Unique identifier |
| `level` | integer | 1=department, 2=municipality |
| `level_name` | object | Level label (local + English) |
| `name.local` | string | Name in local script |
| `name.en` | string | English name |
| `name.slug` | string | URL-safe slug |
| `parent` | object/null | Parent division reference |
| `ancestors` | array | Full ancestor chain |
| `children_count` | object | Count of children per level |
| `zip_codes` | array | Postal codes (where available) |
| `geo.lat` | string | Latitude (WGS84) |
| `geo.lon` | string | Longitude (WGS84) |

Full schema: [data/schema.json](data/schema.json)

## Hierarchy Browse

```
divisions/{department-slug}/
```

Municipalitys are listed inline in each department's README.

## AI Integration

- [llms.txt](docs/llms.txt) — Quick reference for AI agents
- [llms-full.txt](docs/llms-full.txt) — Summary with per-department links
- [Per-department data](docs/llms-full/) — Full data by department

## Citation

```
Colombia Administrative Divisions Dataset (CC-BY-4.0)
URL: https://github.com/open-admin-data/colombia-administrative-divisions
```

See [CITATION.cff](CITATION.cff) for machine-readable citation.

## License

- **Data**: [CC-BY-4.0](LICENSE)

## Related

- [Open Admin Data](https://openadmindata.org) — Browse, search and explore administrative divisions for every country
- [open-admin-data](https://github.com/open-admin-data) — GitHub organization with all country repos
- [ListBase](https://www.listbase.org) — Structured reference data for every country
- [FreeFlags.org](https://www.freeflags.org) — Free flag images for every country
- [Flag CDN](https://www.freeflags.org/cdn/) — Hotlink flag images directly
- [Flag CSS](https://www.freeflags.org/css/) — CSS flag sprites for web projects
- [Flag Collections](https://www.freeflags.org/collections/) — Curated flag image packs
