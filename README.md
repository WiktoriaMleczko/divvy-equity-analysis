# Divvy Bike Use in Chicago's Equity Priority Areas

![Python](https://img.shields.io/badge/Python-3.9-3776AB?logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)
![GeoPandas](https://img.shields.io/badge/GeoPandas-139C5A)
![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?logo=scipy&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)

Divvy trips per resident are more than 10 times higher in the typical Chicago community area outside the city's Equity Priority Areas (EPAs) than inside them, even though stations per resident are about the same. EPAs are communities facing higher levels of adversity. I wanted to know whether this gap holds when I count only trips that start at a Divvy station, which reflects accessibility for residents, and when I adjust for population in each community.

<p align="center">
  <img src="visualizations/trips_and_stations_epa.png" width="480"
       alt="Map of Divvy trips and stations relative to the Equity Priority Area">
</p>

## Key findings

- The median community area outside an EPA has more than 10 times as many trips per resident as one inside.
- Only about 2% of the 750,808 trips started inside an EPA.
- Stations per resident are about the same on both sides, at about 3.4 per 10,000 residents.
- Across all trips, the electric bike share is nearly identical inside and outside EPAs. Among trips that started at a station, e-bikes are a bit less common inside EPAs (65.5% vs. 68.8%).

## Results

| Median per community area | Inside EPA | Outside EPA | p-value |
|---|---|---|---|
| Electric trips per 1,000 residents | 5 | 57 | < 0.001 |
| Classic trips per 1,000 residents | 1.6 | 19 | < 0.001 |
| Stations per 10,000 residents | ~3.4 | ~3.4 | 0.53 |

P-values for the community-level comparisons come from Mann-Whitney tests. A p-value below 0.05 is treated as significant. The stations row shows no meaningful difference, so its high p-value is expected.

| Trips per resident | Stations per resident |
|---|---|
| ![Trips per resident](visualizations/community_rates_boxplot.png) | ![Stations per resident](visualizations/stations_per_resident.png) |

I also looked at bike type. The table below shows the share of trips that were electric. The p-values come from chi-square tests of whether bike type is related to EPA location.

| Trip subset | Inside EPA | Outside EPA | p-value |
|---|---|---|---|
| All trips | 76.0% | 75.4% | 0.11 |
| Station-start trips | 65.5% | 68.8% | < 0.001 |

## How I did it

I started with 768,705 trips from October 2026. I removed trips shorter than one minute or longer than a day, which left 750,808. I used spatial joins to match each trip's start point to the EPA boundary and to a community area. A community area counts as inside the EPA if its representative point falls inside the boundary. Population figures are from the 2010 census by community area, and I calculated trips and in-service stations per resident from those counts.

The station IDs in the trip and station files used different formats, so I matched trips to stations by distance instead. I counted a trip as starting at a station if it began within 2 metres of one. That gave 579,812 station-start trips, about 77% of the total.

Some rows had to be left out. 14,420 trips started outside any community area, so they don't appear in the per-resident rates. Three communities had zero trips of one bike type, so I dropped them from the log-scale plot, since a log scale can't show zero.

I used a chi-square test to check whether bike type is related to EPA location, and a Mann-Whitney test to compare the community-level rates. I chose Mann-Whitney because it doesn't assume the rates follow a normal distribution.

[See the full notebook](divvy-equity-analysis.ipynb)

## Limitations

Trip starts show where bikes were picked up. They don't show whether bikes were available or who was riding. Downtown rates probably include many visitors and commuters, but I haven't tested that directly.

The population data is from 2010, so it may not reflect current residency, especially in areas that have changed a lot since then. I also haven't checked how sensitive the station-start results are to the 2-metre threshold.

The chi-square test assumes each trip is independent. Repeat riders may break that assumption, so I read the station-start result (p < 0.001) with some caution. I also haven't confirmed whether the data includes dockless trips, which could affect the bike type mix.

This analysis covers one month only.

## What I'd do next

I'd look at whether income or distance to the nearest station helps explain the gap, and check other months to see whether it holds across seasons.

## Run it yourself

Put these four files in a `data/` folder:

| File | Source |
|---|---|
| `202610-divvy-tripdata.csv` | [Divvy system data](https://divvybikes.com/system-data) |
| `Divvy_Bicycle_Stations_-_In_Service_20261124.csv` | [Chicago Data Portal](https://data.cityofchicago.org/Transportation/Divvy-Bicycle-Stations/bbyy-e7gq/about_data) |
| `Divvy_Equity_Priority_Area_20261124.geojson` | [Chicago Data Portal](https://data.cityofchicago.org/Transportation/Divvy-Equity-Priority-Area/mdn7-scnt/about_data) |
| `chicago_commpop.geojson` | [GeoDa Data and Lab](https://geodacenter.github.io/data-and-lab/commpop/) |

Then run:

```bash
pip install -r requirements.txt
jupyter notebook divvy-equity-analysis.ipynb
```

*This started as part of a team course project. This analysis is my part.*
