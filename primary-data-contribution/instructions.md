### Contributing Real-World Origin–Destination (OD) Surveys (`JSON`)

To ground **Ruta Rush: Planado Mo Mismo** in real Philippine commuting patterns, we welcome community contributions of Origin–Destination (OD) datasets in our native `.json` schema. Using a single structured JSON file per metro keeps the game 100% offline-ready and zero-dependency while preserving essential metadata—such as the survey year, collecting agency or university, and open-data license—alongside the `zones` list (`id`, `label`, `district`, `q`, `r`, `pop`, `pt_share`) and directed `od_pairs` (`from`, `to`, `pt_trips`, `car_trips`).

Whether you are a transport researcher, student, or local government planner working with household travel surveys, roadside counts, or GTFS/boarding-alighting logs, you can map your study area onto `20` to `26` contiguous hex zones (`A`–`Z`) and submit a pull request to `/data/od-surveys/`. Validated survey files can be loaded directly into the simulator so commuters and students can design 35-passenger bus networks using actual local travel demand.

#### Sample OD Survey File (`/data/od-surveys/cebu_od.json`)

```json
{
  "metro_key": "cebu",
  "metro_name": "Metro Cebu",
  "source": "2025 Metro Cebu Household Travel Survey",
  "license": "CC-BY-4.0",
  "zones": [
    {
      "id": 0,
      "label": "A",
      "district": "Colon Downtown",
      "q": 0,
      "r": 0,
      "pop": 52000,
      "pt_share": 0.64
    },
    {
      "id": 1,
      "label": "B",
      "district": "Fuente Osmeña",
      "q": 1,
      "r": 0,
      "pop": 41000,
      "pt_share": 0.58
    },
    {
      "id": 2,
      "label": "C",
      "district": "Lahug IT Park",
      "q": 1,
      "r": -1,
      "pop": 68000,
      "pt_share": 0.52
    }
  ],
  "od_pairs": [
    {
      "from": "A",
      "to": "B",
      "pt_trips": 4800,
      "car_trips": 2700
    },
    {
      "from": "B",
      "to": "A",
      "pt_trips": 4650,
      "car_trips": 2600
    },
    {
      "from": "A",
      "to": "C",
      "pt_trips": 6200,
      "car_trips": 4100
    }
  ]
}
