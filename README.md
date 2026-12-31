# Fiber routes and data centers in the United States

Where long-haul fiber runs, where data centers are and are being proposed, what goes with new projects, and which counties look likely next. Lower 48 states, December 2026.

Project page: https://sandy9687.github.io/research/us-datacenter-fiber.html

## Main results

| Result | Value |
|---|---|
| Fiber corridors | 128,815 km, merged from 2,298 links |
| Existing data centers | 1,472 in 248 counties; the 10 busiest hold 41% |
| Active projects | 1,043 in 464 counties |
| Within 10 km of fiber | existing 85%, active 76%, people 77%, random land 31% |
| Within 5 km of a 345 kV+ line | existing 44%, active 51%, people 25%, random land 14% |
| Model AUC | 0.82 on unseen states; 0.77 on counties first recorded in 2026 |
| Without fiber / without power | 0.82 / 0.80 on unseen states |
| Likely next | 157 counties; 12 also supported by at least 10 of 20 PNNL IM3 scenarios |

## Data

| Data | Source | Terms |
|---|---|---|
| Fiber paths | iGDB (Anderson and others, IMC 2022), Internet Atlas | cite the paper; GPL-3.0 repository |
| Existing data centers | PNNL IM3 Open Source Data Center Atlas v2026.11.02, from OpenStreetMap | ODbL, (c) OpenStreetMap contributors |
| Projections | PNNL IM3 Projected US Data Center Locations v1.1 | CC BY 4.0 |
| Projects | FracTracker Alliance (2026), U.S. Data Centers Tracker, fractracker.org/data-centers, read through a public ArcGIS Online copy that is updated daily | non-commercial with credit; only county and state totals are included here |
| Fiber service, grid, plants, prices, hazards, climate, people | FCC, HIFLD, EIA, FEMA, NOAA, US Census Bureau | public |

## Limits

- Fiber lines are likely routes along roads, from provider maps of about 2013. They are not surveyed cables.
- The tracker is not a full census, and its dates are when a record was added.
- The model shows association, not cause. Tax breaks, land price, water, substation capacity and local opposition are not included.
- Counties above 2,000 people per square km are screened out of the likely next list by rule.

## Run it

`pip install -r requirements.txt`, then run `us_datacenter_fiber.ipynb` from top to bottom. No key is needed. The first run downloads about 200 MB. The tracker is updated daily, so later runs will give slightly different numbers.
