# Geospatial-hackathon
# Mapping Nigeria's Digital Divide

A geospatial analysis of internet connectivity and socio-economic need in Nigeria, built for the DSN AI Bootcamp Geospatial Hackathon.

## Objective

To investigate connectivity patterns across Nigeria and help identify underserved areas for infrastructure support.

## Data

| Dataset | Format | Role |
|---|---|---|
| Ookla Open Datasets | GeoJSON / CSV | Quarterly network speeds |
| WorldPop population density | Raster (TIFF) | Population density and affected population |
| NBS Multidimensional Poverty Index | Tabular / Shapefile | State-level socio-economic deprivation |

## Method

1. Extracted Ookla quarterly tiles for Nigeria and collected the WorldPop and NBS data.
2. Clipped the data to Local Government Area (LGA) boundaries in QGIS and reprojected to EPSG:32632 (WGS 84 / UTM zone 32N).
3. Spatially joined Ookla download and upload speeds to LGAs, and calculated mean population density with zonal statistics.
4. Merged the NBS poverty data and mapped the results with proportional symbols: colour shows speed, size shows population density.

## Results

Map classes: Good (> 30 Mbps), Moderate (15-30 Mbps), Poor (< 15 Mbps).

| Location | Download speed (Mbps) | Poverty |
|---|---|---|
| Lagos | 45.2 | 4.5% |
| Abuja (FCT) | 38.5 | 12% |
| Port Harcourt | 28.4 | - |
| Umuahia | 18.5 | - |
| Kano | 12.1 | TODO: confirm |
| Sokoto | 6.8 | 75% |
| Maiduguri | 5.2 | 80% |

- In the locations highlighted, higher poverty coincides with slower speeds.
- Kano is densely populated but much slower than Lagos.
- Port Harcourt and Umuahia have moderate speeds.

## Recommendations

- Offer targeted incentives to telecom companies deploying 4G/5G in underserved, low-income areas, such as tax relief, right-of-way fee waivers and spectrum subsidies.
- Establish community tech hubs through state government partnerships, to reduce the barrier of personal data costs.

## Limitations

- Ookla data comes from user-run speed tests, so areas with few tests may be poorly represented.
- Poverty data is state-level and hides variation between LGAs.
- The analysis is descriptive and does not establish that poverty causes slow speeds.
- A single UTM zone (32N) does not cover all of Nigeria, so area and density calculations may be distorted in the far west and east.

