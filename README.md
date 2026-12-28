# Wet-to-Dry Hydroclimatic Sequences Intensify Global Fire Activity

Code used to generate the main figures in:
Kumar, M., Abatzoglou, J. T., Swain, D. L., Hoffman, F. M., Safeeq, M., & Kolden, C. A. (2026). Wet-to-Dry Hydroclimatic Sequences Intensify Global Fire Activity. In revision at Geophysical Research Letters.

## Data
The analysis uses the following datasets, as described in the Methods section of the manuscript:
- MODIS MCD64A1 burned area (Giglio et al., 2018): https://www.earthdata.nasa.gov/data/catalog/lpcloud-mcd64a1-061 (documentation: https://modis-fire.umd.edu/ba.html)
- GloCAB cropland burned area (Hall et al., 2024): https://zenodo.org/records/7860452
- ERA5 reanalysis (Hersbach et al., 2020): https://cds.climate.copernicus.eu/datasets/reanalysis-era5-single-levels
- WWF Terrestrial Ecoregions 2017 (Dinerstein et al., 2017): https://source.coop/cboettig/ecoregion
The maps in Figures 1 and 3 also need the WWF Terrestrial Ecoregions 2017 polygons; and we listed the same data file in this repo as 'Ecoregions2017.shp.'

Sequences are named by the antecedent state (12-month SPEI over the previous fire season) and the concurrent state (3-month SPEI over the current fire season): W = wet (above the 70th percentile), N = neutral, D = dry (below the 30th percentile). For example, WTD = Wet-to-Dry.

## Requirements
Python 3.10 or newer, with numpy, pandas, scipy, matplotlib, geopandas and cartopy.

## Code for Figures
| Figure | Description |
| [Figure1](Figure1.py) | Ecoregion mean burned area percentile (BAp) during Wet-to-Dry, Wet-to-Neutral, Neutral-to-Dry and Dry-to-Dry sequences (a-d) and their distribution across ecoregions (e) |
| [Figure2](Figure2.py) | Median burned area by biome for all nine hydroclimatic sequences |
| [Figure3](Figure3.py) | Burned area during Wet-to-Dry years relative to the long-term mean, by ecoregion (a), by biome (b) and for all nine sequences (c) |
| [Figure4](Figure4.py) | Median burned area of each sequence across the space of antecedent and concurrent SPEI-burned area correlations |
