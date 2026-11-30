# Data sources and licences

| Dataset | Use | Licence / terms |
|---|---|---|
| Statistical Office of the Slovak Republic (SU SR), DATAcube / STATdata, table np3110rr | wages, population, age structure, regional GDP | CC BY 4.0 |
| Census 2021 (SODB 2021), SU SR | religion, ethnicity | CC BY 4.0 |
| UPSVaR / Institut zamestnanosti | registered unemployment | public statistics |
| ESA WorldCover 2021 (10 m) | land cover, forest / cropland / built-up shares | CC BY 4.0 |
| SRTM DEM, served as AWS Terrarium elevation tiles | elevation, ruggedness | NASA, public domain |
| **geoBoundaries gbOpen, SVK ADM2** | district polygons, hex-to-district join, drawn borders | **CC BY 4.0 / ODbL - attribution required** |
| GeoNames | settlement coordinates | CC BY |
| Natural Earth 10m | rivers + lakes, clipped to the national border | public domain |
| Statne lesy TANAP, airport operators, UJD SR / SE a.s., UNESCO, Armed Forces of the SR | visitors, passengers, power plants, heritage, garrisons | public figures |

## geoBoundaries attribution

Administrative boundaries: **geoBoundaries** - https://www.geoboundaries.org

Citation: Runfola, D. et al. (2020). geoBoundaries: A global database of political administrative boundaries. PLoS ONE 15(4): e0231866. https://doi.org/10.1371/journal.pone.0231866

## Note on boundary data

An earlier build used GADM 4.1. GADM permits academic and non-commercial use only and prohibits redistribution, so it has been **replaced with geoBoundaries gbOpen** for this public repository. Do not reintroduce GADM-derived geometry into a publicly redistributed build.

## Model

Built with Qwen (Alibaba). The model wrote the code; source verification, spatial-join rules, proxy calibration, licence checks and QA were done by the author.