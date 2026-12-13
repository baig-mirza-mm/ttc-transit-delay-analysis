# TTC Transit Delay Analysis

An analysis of Toronto Transit Commission (TTC) bus and streetcar delays in 2025 using Python, SQL and public transit schedule data. The project explores where delays occur, when they are most frequent, how long they last and which incident codes recur.

Completed as a group project for DATA 471 (Data Management) at the University of Calgary, Fall 2026.

**Authors:** Afeef Hasan, Talhah Ahmad and Mirza Baig

## Key findings

| Metric | Bus | Streetcar |
| --- | ---: | ---: |
| Reported delays (positive duration) | 55,043 | 11,233 |
| Total delay minutes | 1,287,159 | 252,887 |
| Average delay duration | 23.38 min | 22.51 min |
| Records matched to GTFS routes | 98.76% | 99.34% |

- Over 66,000 positive-duration delay records were analyzed, totaling approximately 1.54 million reported delay minutes.
- Both transit modes recorded their highest hourly incident counts between 2 and 3 p.m.
- Among matched routes, 32 Eglinton West and 504 King recorded the highest incident counts for buses and streetcars, respectively.
- Approximately 99% of positive-duration delay records were matched to GTFS routes.

### Delay patterns by hour

![Hourly delay patterns](visuals/hourly-delays.png)

### Routes with the greatest total reported delay duration

![Route delay minutes](visuals/route-delay-minutes.png)

### Route matching coverage

![Route matching coverage](visuals/route-matching.png)

## Methodology

1. **Data preparation:** Loaded the delay records with pandas, restricted the analysis to 2025, standardized dates and times, extracted numeric route identifiers and derived weekdays.
2. **Database integration:** Stored the data in SQLite using SQLAlchemy and combined positive-duration bus and streetcar delay records into a common table.
3. **Route matching:** Used SQL left joins on standardized route numbers and GTFS transit types to attach route information while retaining unmatched records. Checked route-key uniqueness to avoid double-counting during the join.
4. **Network analysis:** Linked GTFS routes, trips and stop times, aggregating trip and distinct stop counts by route before combining them with delay summaries.
5. **Exploratory analysis:** Compared incident frequencies, total delay minutes and average durations by route, time, date and incident code.

## Data sources

All three datasets were obtained from the City of Toronto Open Data Portal:

- [TTC Bus Delay Data](https://open.toronto.ca/dataset/ttc-bus-delay-data/)
- [TTC Streetcar Delay Data](https://open.toronto.ca/dataset/ttc-streetcar-delay-data/)
- [TTC Routes and Schedules (GTFS)](https://open.toronto.ca/dataset/ttc-routes-and-schedules/)

See also the [GTFS Schedule Reference](https://gtfs.org/documentation/schedule/reference/) for the structure of routes, trips, stops and schedules.

## Technologies

Python, pandas, SQL, SQLite, SQLAlchemy, Jupyter Notebook and Git LFS.

## Repository contents

| File | Description |
| --- | --- |
| [DATA471_Final_Report.ipynb](DATA471_Final_Report.ipynb) | Combined final report, SQL queries and saved analysis results |
| [BusDelay_AFEEF.ipynb](BusDelay_AFEEF.ipynb) | Bus delay exploration by Afeef Hasan |
| [StreetCarDelay_TALHAH.ipynb](StreetCarDelay_TALHAH.ipynb) | Streetcar delay exploration by Talhah Ahmad |
| [JoinData_MIRZA.ipynb](JoinData_MIRZA.ipynb) | GTFS exploration and data integration by Mirza Baig |
| `visuals/` | Selected charts from the final analysis |
| `TTC Routes and Schedules Data/` | GTFS schedule files |
| `TTC_Bus_Delay_Data_2025.csv` and `TTC_Streetcar_Delay_Data_2025.csv` | Source delay records |

## Running the project

Install Python and Git LFS, then run the following commands in a terminal:

```bash
git lfs install
git clone https://github.com/baig-mirza-mm/ttc-transit-delay-analysis.git
cd ttc-transit-delay-analysis
git lfs pull
python -m venv .venv
source .venv/bin/activate
python -m pip install pandas sqlalchemy jupyter
jupyter notebook DATA471_Final_Report.ipynb
```

Run all cells in the final notebook from the repository root. The notebook creates a local SQLite database (`TTC.db`) automatically. The large GTFS `stop_times.txt` file is tracked using Git LFS.

## Limitations

- The delay data covers 2025, while the GTFS schedule snapshot is from 2026. Trip and stop counts provide network context, not historical service exposure for 2025.
- Raw delay counts are not normalized by trips operated or passenger volume and should not be interpreted as comparative reliability rates.
- Some route identifiers could not be matched, and duplicate-looking records were retained because distinct incidents could share the same recorded attributes.
- Ambiguous delay durations, including values of 999 minutes, were retained in the original analysis; these may affect duration-based summaries.

## Team contributions

| Contributor | Primary responsibilities |
| --- | --- |
| **Afeef Hasan** | Bus delay data exploration, attribute identification, SQL-based data checks and analysis of delay frequency and duration by route and time. |
| **Talhah Ahmad** | Streetcar delay data exploration and SQL analysis of routes, incident categories, locations and time-of-day patterns. |
| **Mirza Baig** | GTFS route and schedule exploration, route identifier standardization, integration of bus and streetcar records with GTFS data, join validation and route-matching coverage analysis. |

The final report combines the work of all three contributors. This repository is a portfolio copy of the original group project, shared with the team's permission and retaining the original commit history.
