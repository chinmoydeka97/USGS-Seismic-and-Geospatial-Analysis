# Global Seismic Activity & Geospatial Analysis

An exploratory geospatial and geophysical analysis of live global seismic sensor data from the **United States Geological Survey (USGS)**, covering 30 days of worldwide seismic events.

![Global Seismic Activity Map](Global_Seismic_Map.png)

## Project Overview
Raw geophysical sensor feeds contain non-tectonic noise (such as quarry blasts, explosions, and ice quakes) alongside missing measurements. This project builds a clean Python pipeline to ingest live USGS data, filter for true seismic events, classify earthquakes by geophysical focal depth, and map global tectonic plate boundaries directly from raw latitude/longitude coordinates.

## Key Findings (30-Day Snapshot)
* **Signal vs. Noise:** Filtered ~10,886 raw sensor recordings down to **10,703 verified earthquakes**, removing non-tectonic events (quarry blasts, explosions, ice quakes, landslides) and incomplete records.
* **Strongest Event:** Recorded a **7.4 magnitude** earthquake in Alaska as the peak event in this 30-day window.
* **Focal Depth Distribution:** Nearly **90%** of recorded earthquakes occurred in the shallow crust (<70 km), while intermediate (70–300 km) and deep-focus (>300 km) quakes clustered strictly along subduction zones.
* **Tectonic Visualization:** Plotting coordinates scaled by magnitude ($M^{2.5}$) and colored by focal depth clearly reveals the Pacific Ring of Fire, the Mid-Atlantic Ridge, the Himalayan belt, and deep subduction zones reaching depths near 600 km.

## Tech Stack
* **Python 3**
* **Pandas** — Data ingestion, cleaning, filtering, and depth binning (`pd.cut`)
* **Matplotlib** — Multi-variable geospatial scatter plotting (coordinates, depth color-mapping, magnitude scaling)
* **Google Colab** — Interactive notebook environment

## Data Source
Live 30-day seismic feed provided by the [USGS Earthquake Hazards Program](https://earthquake.usgs.gov/earthquakes/feed/v1.0/csv.php) (`all_month.csv`).

## How to Run
1. Open `USGS_Seismic_Analysis.ipynb` in Google Colab or Jupyter Notebook.
2. Run all cells (`Runtime → Run all`) to pull the latest 30-day USGS feed and regenerate the analysis and map.
