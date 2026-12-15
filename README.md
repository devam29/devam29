# Dev Shree Saini

MSc Geomatics Engineering @ ETH Zurich &middot; Earth observation, geospatial machine learning, and natural hazards.

[![Portfolio](https://img.shields.io/badge/Portfolio-devam29.github.io-1d5d8c?style=flat-square)](https://devam29.github.io/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-devshreesaini-0A66C2?style=flat-square&logo=linkedin)](https://www.linkedin.com/in/devshreesaini)
[![Google Scholar](https://img.shields.io/badge/Scholar-Publications-4285F4?style=flat-square&logo=googlescholar)](https://scholar.google.com/citations?user=WFhp_GkAAAAJ&hl=en)
[![Email](https://img.shields.io/badge/Email-devamss29@gmail.com-334155?style=flat-square)](mailto:devamss29@gmail.com)

---

MSc student in Geomatics Engineering at **ETH Zurich** (graduating May 2027), working on my Master's thesis with **ETH Zurich and WSL-SLF** on deep learning for polygon-based avalanche release area mapping. I also work part-time as a Research Intern at the **Remote Sensing Laboratories (University of Zurich)** on the ESA BioScale satellite mission concept for biodiversity monitoring, developing a transfer function between Sentinel-2 and CHIME-like hyperspectral data.

---

### Selected Work

**Avalanche Release Area Mapping with Deep Learning** — *MSc Thesis, ETH Zurich & WSL-SLF (Dec 2026 – May 2027)*
Mapping potential avalanche release areas (PRAs) as individual polygons from high-resolution terrain models across return periods, testing transfer to coarser global DEMs and validating against observed avalanches.
`Pipeline: High-res DEMs -> PyTorch Polygon Model -> Global DEM Transfer -> Validation`
&rarr; [Project page](https://devam29.github.io/projects/avalanche-pra.html)

**Heavy Precipitation Detection from GNSS Zenith Wet Delay** — *ETH Zurich (Semester Project 1 & Space Geodesy RA)*
Benchmarked PyTorch LSTM (**F1 0.70**), 1D U-Net, and XGBoost on GNSS Zenith Wet Delay and ERA5 reanalysis; scaled to 12 years across ~5,500 European stations and presented at the Swiss Geoscience Meeting, Bern (Dec 2025).
`Pipeline: GNSS ZWD + ERA5 (NetCDF/GRIB) -> QC & Filtering -> LSTM / U-Net / XGBoost -> Rainfall Detection`
&rarr; [Code](https://github.com/devam29/gnss-precipitation-detection) &middot; [Interactive Station Map](https://devam29.github.io/gnss_map_visualization/) &middot; [Project page](https://devam29.github.io/projects/gnss-precipitation.html) &middot; [ETH Report](https://www.research-collection.ethz.ch/handle/20.500.11850/740422)

**Better Maps of Plant Functional Traits** — *ETH Zurich (Semester Project 2, toward `planttraits.earth` v2)*
Jointly mapping 37 plant functional traits globally at 1 km and 22 km resolutions with CNN, Multi-Task Learning, and Mixture-of-Experts models fusing 150-channel EO data with GBIF and sPlot records.
`Pipeline: 150-ch EO + GBIF / sPlot -> CNN / MTL / MoE -> 37 Global Trait Maps`
&rarr; [Code](https://github.com/devam29/plant-traits-earth-v2) &middot; [Interactive Global Maps](https://devam29.github.io/projects/plant-traits.html)

**MapSAM2: Foundation Model for Map Segmentation** — *ETH Zurich · IEEE TGRS (2026)*
Co-authored adaptation of the SAM2 foundation model for automatic segmentation of historical map images and time series using video-based tile processing.
&rarr; [Paper (IEEE TGRS)](https://doi.org/10.1109/TGRS.2026.3678420)

**Other Public Projects**
- **[Impact500](https://github.com/devam29/Impact500)** — Sustainability & emissions scoring pipeline (CDP, SBTi, Climate TRACE) and SvelteKit explorer for S&P 500 companies.
- **[OrbitWatch](https://github.com/devam29/orbitwatch)** — Real-time 3D Earth satellite tracking and Earth observation web application (`satellite.js`, JavaScript).
- **[DeutschReel](https://github.com/devam29/deutschreel)** — Interactive German learning web app (A1–B1 Goethe vocabulary & grammar, Next.js 15 & TypeScript).

---

### Core Stack

- **Programming & ML:** Python, PyTorch, NumPy, Pandas, XGBoost, Git
- **Earth Observation & Weather:** Sentinel-1/2, EnMAP, Hyperspectral, GNSS, ERA5, NetCDF, GRIB
- **Geospatial & Hazards:** GeoPandas, Rasterio, QGIS, ArcGIS, xarray, HEC-RAS, SWAT

Zurich, Switzerland &middot; Open to full-time graduate roles and internships in Switzerland from May 2027.
