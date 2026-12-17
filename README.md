# Tableau Ops Dashboards

Documentation for operations dashboards built in Tableau: KPI definitions, calculated fields, sheet and dashboard layout.

> Sample data only. Everything here uses the synthetic dataset in [operational-deficit-manday-tracker](https://github.com/prafullsaxena1/operational-deficit-manday-tracker).

By **Prafull Saxena** — Data Visualization & MIS Analyst (Apple Maps, Waymo & Google Maps Ops @ Cognizant)
[LinkedIn](https://www.linkedin.com/in/prafull-saxena) · [Tableau Public](https://public.tableau.com/app/profile/prafull.saxena1791/vizzes)

**Live on Tableau Public:** [Manday Deficit by Program and Location (Sample Data)](https://public.tableau.com/app/profile/prafull.saxena1791/viz/MandayDeficitbyProgramandLocationSampleData/Mandaydeficitbyprogramandlocation)

## Dashboard 1: Operational Capacity & Shrinkage Overview (Sample Data)

Size: Desktop Browser 1000 × 800.

| Sheet | Chart | Purpose |
|---|---|---|
| KPI strip | 4 text tiles | Planned, Actual, Manday Deficit, Efficiency % |
| Deficit trend | Line, Month | Spot seasonal capacity loss |
| Deficit by program | Horizontal bar | Where the gap sits |
| Shrinkage vs SLA | Scatter, one dot per row | Does a bigger gap hurt SLA? |
| Location heatmap | Highlight table, Program × Location | Efficiency % by cell |

## Calculated fields

```
Manday Deficit      = SUM([Planned_Mandays]) - SUM([Actual_Mandays])
Efficiency %        = SUM([Actual_Mandays]) / SUM([Planned_Mandays])
Tickets per Manday  = SUM([Tickets_Processed]) / SUM([Actual_Mandays])
Deficit %           = [Manday Deficit] / SUM([Planned_Mandays])
Month Date          = DATE(DATEPARSE("yyyy-MM", [Month]))
```

## Design rules used

- One accent colour for deficit (red) and one for efficiency (blue); grey for context.
- Every number traces to a calculated field above; no hard-coded values.
- Weighted measures (SLA) are weighted by actual mandays, not averaged per row.

## KPI glossary

See the data dictionary and KPI table in the tracker repo README.

Topics: `tableau` `data-visualization` `dashboard` `business-intelligence` `kpi` `operations-analytics`
