# European Aviation CO₂ Emissions Analytics

End-to-end emissions analytics on **Microsoft Fabric**: ingest EUROCONTROL data, model it in a lakehouse, and explore CO₂, flight activity and efficiency across European states in Power BI.

![EU Aviation CO₂ Dashboard](dashboards/screenshots/eu_co2_image.png)

## At a glance

| Metric | Value |
|---|---|
| Period | 2010–2025, monthly, by state |
| Flights analysed | ~135 million |
| CO₂ quantified | ~2.8 billion tonnes |
| Average CO₂ per flight | ~20.93 tonnes |

Values are for the full dataset; dashboard filters change them.

## Key insights

- Emissions fell sharply in 2020 (COVID) and recovered strongly from 2021.
- Activity and emissions peak in the summer months.
- CO₂ per flight varies widely by country, pointing to fleet and stage-length differences.

## Architecture

```
EUROCONTROL CSVs → PySpark notebook → Fabric Lakehouse → SQL → Semantic model → Power BI
```

| Folder | What's in it |
|---|---|
| `src/` | Ingestion, enrichment (country reference data), transformation, lakehouse writer |
| `notebooks/` | Fabric extraction notebook |
| `models/` | Semantic model |
| `dashboards/` | Power BI report and screenshots |
| `docs/` | Architecture, pipeline, data sources and use cases |

## Data sources

- [EUROCONTROL CO₂ emissions by state](https://www.eurocontrol.int/performance/data/download/csv) (2010–2025)
- [REST Countries](https://restcountries.com/) for country, region and population enrichment

## Why it matters

Supports network planning, fleet decisions and sustainability reporting (for example CORSIA and EU ETS context).

**Stack:** Microsoft Fabric · PySpark · SQL · Power BI

**Author:** [Felix Ogutu Odhiambo](https://www.linkedin.com/in/felixogutuodhiambo/), Data Ecosystem Specialist, aviation
