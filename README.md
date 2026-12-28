# Divvy Bike Use in Chicago's Equity Priority Areas

![Python](https://img.shields.io/badge/Python-3.9-3776AB?logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)
![GeoPandas](https://img.shields.io/badge/GeoPandas-139C5A)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)

I wanted to see whether people use Divvy differently inside and outside Chicago's
Equity Priority Areas (EPAs), which are communities facing higher levels of adversity.
The short answer: the typical number of stations per resident is about the same, but
the median community area outside EPAs has more than 10 times as many trips per
resident. Only about 2% of trips started inside an EPA.

<p align="center">
  <img src="visualizations/trips_and_stations_epa.png" width="480"
       alt="Map of Divvy trips and stations relative to the Equity Priority Area">
</p>

## What I found

| Median per community area | Inside EPA | Outside EPA | p-value |
|---|---|---|---|
| Electric trips per 1,000 residents | 5 | 57 | < 0.001 |
| Classic trips per 1,000 residents | 1.6 | 19 | < 0.001 |
| Stations per 10,000 residents | ~3.4 | ~3.4 | 0.53 |

| Trips per resident | Stations per resident |
|---|---|
| ![Trips per resident](visualizations/community_rates_boxplot.png) | ![Stations per resident](visualizations/stations_per_resident.png) |

I started by looking at bike type, but across all trips it was almost the same: 76.0%
electric inside EPAs and 75.4% outside (p = 0.11). When I only counted trips that
started at a station, the electric share was a bit lower inside (65.5% vs. 68.8%,
p < 0.001).

## How I did it
I cleaned the October 2026 trip data (removing trips under a minute or over a day),
which left 750,808 trips. Then I used spatial joins to match trips to the EPA and
trips and stations to community areas. A community area counts as inside the EPA if
a representative point within it falls in the EPA boundary. I adjusted for population
and tested the differences with chi-square and Mann-Whitney tests.

The station IDs in the two files didn't match, so I counted a trip as starting at a
station if it was within 2 metres of one.

[See the full notebook](divvy-equity-analysis.ipynb)

## Limitations
Trip starts show where bikes were picked up, not whether bikes were available or who
was riding. Downtown numbers probably include a lot of visitors and commuters. The
population data is from 2010.

## What I'd do next
I'd look at whether income or distance to the nearest station helps explain the gap,
and check other months to see if it holds across seasons.

## Run it yourself
Put these four files in a `data/` folder:

| File | Source |
|---|---|
| `202610-divvy-tripdata.csv` | [Divvy system data](https://divvybikes.com/system-data) |
| `Divvy_Bicycle_Stations_-_In_Service_20261124.csv` | [Chicago Data Portal](https://data.cityofchicago.org/Transportation/Divvy-Bicycle-Stations/bbyy-e7gq/about_data) |
| `Divvy_Equity_Priority_Area_20261124.geojson` | [Chicago Data Portal](https://data.cityofchicago.org/Transportation/Divvy-Equity-Priority-Area/mdn7-scnt/about_data) |
| `chicago_commpop.geojson` | [GeoDa Data and Lab](https://geodacenter.github.io/data-and-lab/commpop/) |

Then run:

    pip install -r requirements.txt
    jupyter notebook divvy-equity-analysis.ipynb

*This started as part of a team course project. This analysis is my part.*
