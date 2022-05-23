# List of potential data sources for project:

## Water chemistry
- NLA
- LAGOS
- [SWatCH database](https://zenodo.org/record/4559696) and [paper](https://essd.copernicus.org/preprints/essd-2021-43/essd-2021-43.pdf)

## Reservoir/dam inventories

- [HILARRI](https://hydrosource.ornl.gov/dataset/hydropower-infrastructure-lakes-reservoirs-and-rivers-HILARRI)
- [GrAND](https://globaldamwatch.org/grand/)
- **[National Inventory of Dams](www.nid.usace.army.mil) (Includes dam/reservoir type and purpose!)** <-- Merge with LAGOS or NLA


## Spatial data
- [GeoDAR](https://zenodo.org/record/6163413): location of over 22,000 dams and 21,000 reservoirs globally. No chemistry data, would need to merge with NLA, LAGOS, etc. Includes reservoir volume estimated as V (in 10^6 m^3) = 0.678 *((A*h)^0.9229) where A = area in km2 and h = dam height in m. R = 0.92; if h was missing, V was estimated as V = 30.684*(A^0.9578), R = 0.80.



