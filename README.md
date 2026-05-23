# Where Reefs Fail, Data Prevails
### Leveraging Digital Twin & Edge AI to Predict and Protect ASEAN's Coral Triangle


[![Python Version](https://img.shields.io/badge/Python-3.12.4-3776AB.svg?style=flat&logo=python)](https://www.python.org/)
[![Frameworks](https://img.shields.io/badge/Frameworks-Pandas%2C%20NumPy%2C%20GeoPandas%2C%20Matplotlib-purple.svg)](#)
[![Forecasting](https://img.shields.io/badge/Forecasting-Prophet%2C%20ARIMAX%2C%20Logistic%20Growth-orange.svg)](#)
[![Visualization](https://img.shields.io/badge/Visualization-Infographic%20%26%20Analysis-blue.svg)](#)

This project presents a data-driven visualization and analysis of coral reef health in Southeast Asia's Coral Triangle. It integrates geospatial distribution data, historical coral cover records, bleaching event timelines, and multi-scenario forecasting to explore reef degradation trends and propose a predictive, AI-powered conservation framework.

The project was developed as a submission for **DOKTER DATA 2026**, a national data analytics and visualization competition.

## Project Overview

Coral reefs in the Coral Triangle — spanning Indonesia, the Philippines, Malaysia, and neighboring ASEAN nations — sustain over 120 million livelihoods and harbor 76% of global coral species. Yet escalating bleaching events and human pressures have pushed these ecosystems toward a critical tipping point.

This project focuses on:
- Mapping global coral reef distribution and density, with emphasis on Southeast Asia
- Analyzing hard coral cover trends and the impact of global bleaching events (1998, 2010, 2016)
- Comparing ASEAN versus global coral cover trajectories over time
- Forecasting coral cover through 2050 under Business-as-Usual (BAU) and mitigation scenarios
- Proposing ACIS (Autonomous Coral Intelligence System), a data-driven framework combining Digital Twin technology and Edge AI to shift conservation from reactive to predictive

## Infographic Result

The final infographic can be accessed here:

**→ [View Full Infographic on Google Drive](https://drive.google.com/file/d/1Jl1MEyblUVT3DVg82tjo24a6iuu9z1nU/view?usp=sharing)**

## Project Structure

```
.
├── src/
│   ├── notebook.ipynb                    # Main visualization notebook (Vis 1, 3, 4)
│   ├── coral_forecast_asean.ipynb        # Forecasting notebook (Vis 5)
│   ├── coral_reef_distribution_map.png   # Coral reef density heatmap (v1)
│   ├── coral_reef_distribution_map2.png  # Coral reef density heatmap (v2)
│   ├── coral_reef_map_v3.png             # Coral reef polygon map
│   ├── coral_cover_bcodmo.png            # Historical coral cover trend (v1)
│   ├── coral_cover_bcodmo_v2.png         # Historical coral cover trend (v2)
│   ├── coral_cover_bcodmo_v3.png         # Historical coral cover trend (final)
│   ├── coral_vs_algae_global_asean.png   # Coral vs algae cover comparison
│   ├── combined_hardcoral_algae_cover.png
│   ├── eda_asean_coral.png               # EDA output
│   ├── forecast_arimax.png               # ARIMAX forecast output
│   ├── forecast_prophet.png              # Prophet forecast output
│   ├── forecast_final_scenarios.png      # Final two-scenario forecast
│   ├── hindcast_arimax.png               # ARIMAX rolling-origin hindcast
│   ├── output vis 5 biru.png             # Final vis variant (blue)
│   ├── output vis 5 coral.png            # Final vis variant (coral)
│   ├── output vis 5 merah.png            # Final vis variant (red)
│   └── ne_110m_land.*                    # Natural Earth land shapefile (basemap)
└── README.md
```

## Data Sources

The analysis integrates the following datasets:
- **WCMC008 CoralReef2018** — Global coral reef distribution (polygon & point shapefiles) from the World Conservation Monitoring Centre
- **BCO-DMO Global Bleaching & Environmental Dataset** — Time-series coral cover and bleaching observations (1997–2019)
- **Natural Earth 110m Land** — World basemap for geospatial rendering

## Tools & Technologies

| Category | Tools |
|---|---|
| Language | Python 3.12 |
| Data Analysis | Pandas, NumPy |
| Geospatial | GeoPandas, Shapely |
| Visualization | Matplotlib, SciPy |
| Forecasting | Prophet, pmdarima (ARIMAX), Logistic Growth |
| Evaluation | scikit-learn (MAE, RMSE) |
| Domain | Marine Ecology, Conservation Analytics, Smart Grid Systems |

## Contributors

- Aufii Fathin Nabila
- Batsnah Nabila Zahidah
