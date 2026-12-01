# Toronto Fire Response: Who waits longest for the Fire Department?

Do some Toronto neighbourhoods wait longer for the first fire truck, and is the gap
explained by distance to the nearest station, time of day, or neighbourhood makeup?

**Live dashboard:** https://zarinhq.github.io/toronto-fire-response/dashboard/

The project uses only Toronto Open Data. Everything, from the raw files to the final
tables, charts and dashboard numbers, is rebuilt with one command.

## Main findings
- The typical wait from alarm to first arrival is about 5 minutes (median 304 s). Nine in ten waits are under about 7 minutes 15 seconds.
- Distance to the nearest station is the biggest factor. Fires in the closest quarter wait a median 4:09 and fires in the furthest quarter wait 5:59. Each extra kilometre goes with about 29% longer waits (range 18% to 31% depending on how distance is measured, see `outputs/tables/robustness_distance.csv`).
- Night-time alarms wait about 16% longer than daytime ones. Weekends make no clear difference.
- Neighbourhood income and share of seniors show no clear effect once distance is accounted for.
- After allowing for distance, time of day and year, 30 of 158 neighbourhoods are still clearly slower than expected and 35 are clearly faster (65 in total).
  A shuffle test, which randomly reassigns the neighbourhood labels 1,000 times, flags about 0.01 neighbourhoods on average (never more than 3), so the real pattern is not luck.
- Five neighbourhoods are both clearly slower than expected and in the top quarter for two crude fire-risk proxies
  (older buildings, tall apartment buildings): Flemingdon Park, Fenside-Parkwoods, Parkwoods-O'Connor Hills,
  Don Valley Village and Mount Olive-Silverstone-Jamestown. This is a screening result, not proof of under-service.

Exact numbers are in `outputs/key_numbers.json` and `outputs/tables/`.

## The dashboard
The dashboard is a static website (plain HTML, CSS and JavaScript) in `dashboard/`. It has seven pages: Overview, Map, Factors, Slow list, Wards, Data quality and Method.

- Online: https://zarinhq.github.io/toronto-fire-response/dashboard/
- On your computer: open `dashboard/index.html` in a browser.
- After re-running the analysis, refresh its numbers with `python dashboard/build_data.py`. This only reads `outputs/` and `data/raw/` and writes one file, `dashboard/data.js`.

## How to run the analysis
1. Put the five raw files in `data/raw/` (see "Data" below).
2. Open a terminal in this folder and create and activate an environment: `python -m venv .venv` then `source .venv/bin/activate`
3. Install the packages once: `pip install -r requirements.txt`
4. Run everything: `python run_all.py` (about 10 to 20 seconds)
5. Run the tests: `python -m pytest -q`

To run only some steps: `python run_all.py models charts`
(step names: clean, geo, context, describe, models, robustness, charts, checks, compare).
To change an analysis choice (longest wait kept, number of shuffles, ...) edit `config.py`.

## What each step does
| Step | File | Notebook it came from | Output |
|---|---|---|---|
| clean | `pipeline/clean.py` | 02 | cleaned incidents and an audit of every removal |
| geo | `pipeline/geo.py` | 03 | each incident placed in a neighbourhood, distance to stations |
| context | `pipeline/context.py` | 05 | five census measures per neighbourhood |
| describe | `pipeline/describe.py` | 04 | waits by year, time of day, distance, neighbourhood |
| models | `pipeline/models.py` | 06 | three models and each neighbourhood's delay beyond what is expected |
| robustness | `pipeline/robustness.py` | 07 | nine distance checks, ranking stability, shuffle test |
| charts | `pipeline/charts.py` | 06b | map and dot plot |
| checks | `pipeline/checks.py` | none | 17 automatic data checks; stops the run if one fails |
| compare | `pipeline/compare.py` | none | confirms results match the notebooks |

Outputs go to `outputs/` (`data/`, `tables/`, `figures/`), so the notebooks' own files in `data/processed/` are never overwritten.

## Data (all from Toronto Open Data, open.toronto.ca)
- Fire Incidents: `Fire Incidents Data.csv`
- Fire Station Locations: `fire-station-locations - 4326.csv`
- Neighbourhoods (158 model): `Neighbourhoods - 4326.csv`
- Neighbourhood Profiles 2021 (158 model): `neighbourhood-profiles-2021-158-model.xlsx`
- Toronto Fire Services Run Areas: `toronto-fire-services-run-areas - 4326.csv` (used only as a data check)

The raw files are not included in this repository. Download them from open.toronto.ca and keep the file names above. The data is published by the City of Toronto under the Open Government Licence – Toronto.

## Quality control
- 17 automatic data checks (`pipeline/checks.py`) cover the incidents, the boundary, station and census files, and the final results. If one fails, the run stops and says exactly what is wrong.
- 6 unit tests (`tests/test_pipeline.py`) check the cleaning step, the degrees-to-kilometres conversion, the point-in-polygon test, a regression that must recover a known effect, and the shrinkage step.
- A comparison step confirms the pipeline's numbers match the notebooks.

## Method in brief
- Wait = first-arrival time minus alarm time (includes dispatch and turnout, not only driving).
- Kept: Fire and Explosion incidents with waits of 10 s to 3,600 s (36,564 rows to 26,168).
- Incidents are placed in neighbourhoods by point-in-polygon; distance is straight-line km to the nearest station.
- Models are on log(wait) with standard errors clustered by neighbourhood.
- Each neighbourhood's "delay beyond expected" is the average leftover after distance, time of day, weekend and year,
  pulled toward zero when it has few incidents.

## Limitations
- Straight-line distance, not drive time. About 64% of incidents share an exact coordinate with another, so locations are approximate.
- The wait includes dispatch and turnout time, not only travel.
- The distance effect depends on the definition: about 29% per km (nearest station) vs about 18% (station recorded in the incident).
- The share of waits under 2 minutes jumped from about 1% to 6-7% in 2023-24, which looks like a recording change. Results hold with and without those waits.
- The file is a subset of fire calls (about 1,900 per year), not every call, so station workload is not measured.
- Census data are from 2021 but are applied to incidents from 2011 to 2024.
- "Slower than expected" is not the same as "underserved"; the cause is not known.
- The risk measure uses two crude proxies (building age and tall apartments).
- 26 incidents have a station code that does not match a known station; they are kept.

Read the full article: https://medium.com/@zthoque/toronto-fire-response-who-waits-longest-for-the-fire-department-3a09645f7f17