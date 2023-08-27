# SCL city indicators methodology

## CTY-1: Urban population density

## CTY-3: Share of urban area in slums or informal settlements

### Indicator description
Percent of urban land that was informal settlement in 2022

### Data sources
_Country boundaries_ The [Large Scale International Boundary](https://developers.google.com/earth-engine/datasets/catalog/USDOS_LSIB_2017) (LSIB), produced by the United States Department of State, Office of the Geographer. It is based on We used the detailed 2017 version as stored in Google Earth Engine.

_Urban extents_ Methods used to generate the urban extent boundaries are based on the methods developed for the 2016 edition of the [Atlas of Urban Expansion](http://www.atlasofurbanexpansion.org/data) (AUE). Inputs used are the global database of city centroids developed by the AUE team and the BUILT-S built-up surface product from that [GHSL Data Package P2023](https://ghsl.jrc.ec.europa.eu/datasets.php), with a built-up thresholder percentage of 10percent or greater. Starting from the city centroid, the algorithm identifies urban built-up clusters of sufficient proximity to each other to generate an urban extent for each city.

_Informality_ Informal areas are those classified as _informal subdivision_ or _atomistic subdivision_ in the Intraurban Land Use dataset (Guzder-Williams et al. 2023). Classification is based on machine-learning analysis of visual characteristics and spatial arrangement of built structures in Sentinel-2 satellite imagery of 4000+ cities worldwide with population exceeding 100,000. Spatial resolution is 5 meters. Atomistic-subdivision areas are those whose residential development seems to have occurred before formal planning was established. Some of these areas might currently receive formal services. Informal-subdivision areas appear to exist without formal planning or services. Areas known to be informal are sometimes classified as atomistic and sometimes as informal, so we include both as informal here.

### Calculation
We calculated this indicator as follows:
1. We used the metropolitan areas identified in the urban extent dataset to generate a set of polygons that (1) do not overlap with each other and (2) do not cross international borders.
1. Do the following for each metropolitan area identified in the urban extents dataset:
1. Create an informality map by reclassifying the intraurban land use map such that the _atomistic subdivision_ and _informal subdivision_ classes are classified as _informal_
    1. Clip the informality map to the boundary of the urban extent
    1. Calculate the area classified as informal within the urban extent, and calculate total area within the urban extent
1. Sum informal areas and total areas across all urban extents, and store these values with their respective countries
1. For each country, sum the informal areas and the total areas across urban extents, and report summed informal area divided by summed total area

Spatial subsetting and pixel-level calculations were performed in Google Earth Engine using [this script](https://github.com/wri/SCL-cities/blob/main/CTY-3_informalarea.ipynb).

### Limitations
* Accuracy is limited by the accuracy and precision of the component datasets
* Even some areas classified by the Intraurban Land Use dataset as _atomistic subdivision_ might receive formal services

## CTY-4: Urban GHG emissions per capita

### Indicator description
Tonnes of greenhouse gas, as CO<sub>2</sub>-equivalent, emitted per capita from urban areas in 2020

### Data sources
_Country boundaries_ The [Large Scale International Boundary](https://developers.google.com/earth-engine/datasets/catalog/USDOS_LSIB_2017) (LSIB), produced by the United States Department of State, Office of the Geographer. It is based on We used the detailed 2017 version as stored in Google Earth Engine.

_Urban extents_ Methods used to generate the urban extent boundaries are based on the methods developed for the 2016 edition of the [Atlas of Urban Expansion](http://www.atlasofurbanexpansion.org/data) (AUE). Inputs used are the global database of city centroids developed by the AUE team and the BUILT-S built-up surface product from that [GHSL Data Package P2023](https://ghsl.jrc.ec.europa.eu/datasets.php), with a built-up thresholder percentage of 10percent or greater. Starting from the city centroid, the algorithm identifies urban built-up clusters of sufficient proximity to each other to generate an urban extent for each city.

_Population_ [WorldPop](https://worldpop.org/)'s [100m Gridded dataset](https://developers.google.com/earth-engine/datasets/catalog/WorldPop_GP_100m_pop), which is based on national census data and machine-learning analysis of satellite imagery. We used the 2015 and 2020 data as stored in Google Earth Engine.

_GHG emissions_ [EDGAR](https://edgar.jrc.ec.europa.eu/), a project of the European Commission, Joint Research Centre, provides annual emissions data as global rasters with 0.1 degree spatial resolution (EU 2021). Emission data are provided for carbon dioxide (disaggregated into short-cycle organic and all sources excluding short-cycle organic), methane, and nitrous oxide. (The short-term organic carbon cycle is the carbon cycle that involves the life cycles of living organisms, as opposed to carbon in fossil fuels and inorganic processes.)

### Calculation
We calculated this indicator as follows:
1. We used the metropolitan areas identified in the urban extent dataset to generate a set of polygons that (1) do not overlap with each other and (2) do not cross international borders.
1. Do the following for each metropolitan area identified in the urban extents dataset:
    1. Clip the GHG emissions raster and the population raster to the boundary of the urban extent
    1. Sum the emissions for each GHG species and store the value with the respective country
    1. Sum the population and store the value with the respective country
1. For each country, sum the emissions of each GHG species, and convert to CO<sub2</sub>-equivalent (CO<sub>2</sub>e) using the 100-year global warming potential (GWP<sub>100</sub>) according to the table below
1. For each country, report total CO<sub>2</sub>e divided by total population

| GHG species |  GWP<sub>100</sub> | GWP source |
|------|------------|----------------|
| Methane (CH<sub>4</sub>) | 28 | [IPCC AR5](https://www.ipcc.ch/site/assets/uploads/2018/02/WG1AR5_Chapter08_FINAL.pdf)  Table 8.A.1 |
| Carbon dioxide (CO<sub>2</sub>) | 1 | definition of GWP |
| Nitrogen oxides (NO<sub>x</sub>) | -10.34 | global values reported in [IPCC AR5](https://www.ipcc.ch  |

### Limitations
* Accuracy is limited by the accuracy and precision of the component datasets.
* Different GHG species have different lifetimes and energy-absorption behaviors. Using a 100-year GWP to express all emissions in terms of CO<sub>2</sub>e obscures these differences.


## CTY-5: Outward expansion of built-up area over time
### Indicator description
Rate of horizontal expansion of built-up areas in urban regions, divided by rate of population growth in urban regions, where rate is over the period 2015-2020

### Data sources

_Country boundaries_ The [Large Scale International Boundary](https://developers.google.com/earth-engine/datasets/catalog/USDOS_LSIB_2017) (LSIB), produced by the United States Department of State, Office of the Geographer. It is based on We used the detailed 2017 version as stored in Google Earth Engine.

_Urban extents_ Methods used to generate the urban extent boundaries are based on the methods developed for the 2016 edition of the [Atlas of Urban Expansion](http://www.atlasofurbanexpansion.org/data) (AUE). Inputs used are the global database of city centroids developed by the AUE team and the BUILT-S built-up surface product from that [GHSL Data Package P2023](https://ghsl.jrc.ec.europa.eu/datasets.php), with a built-up thresholder percentage of 10percent or greater. Starting from the city centroid, the algorithm identifies urban built-up clusters of sufficient proximity to each other to generate an urban extent for each city.

_Population_ [WorldPop](https://worldpop.org/)'s [100m Gridded dataset](https://developers.google.com/earth-engine/datasets/catalog/WorldPop_GP_100m_pop), which is based on national census data and machine-learning analysis of satellite imagery. We used the 2015 and 2020 data as stored in Google Earth Engine.

_Built-up area_ The Global Human Settlement Layer [GHS-BUILT-S](https://ghsl.jrc.ec.europa.eu/datasets.php#inline-nav-ghs_buS2023), which describe the area of built-up surfaces at a 10-meter resolution (Pesaresi and Politis 2023). Data are based on analysis of Sentinel-2 satellite imagery.

### Calculation
1. We used the metropolitan areas identified in the urban extent dataset to generate a set of polygons that (1) do not overlap with each other and (2) do not cross international borders.
1. Do the following for each metropolitan area identified in the urban extents dataset:
    1. Clip the 2015 and 2020 built-up area rasters and the 2015 and 2020 population rasters to the boundary of the urban extent
    1. Store the area and population values for each year with the respective country
1. For each country, sum the areas and the populations across all urban extents
1. Find the rate of built-up area expansion as $\frac{A_{2020} - A_{2015}}{A_{2015}}$ and the rate of population growth as $\frac{pop_{2020} - pop_{2015}}{pop_{2015}}$, where $A_{year}$ and $pop_{year}$ are total built-up area and total population in year $year$, respectively

### Limitations



## CTY-6: Vegetated area within metropolitan boundaries
### Overview

### Data sources
_Country boundaries_ The [Large Scale International Boundary](https://developers.google.com/earth-engine/datasets/catalog/USDOS_LSIB_2017) (LSIB), produced by the United States Department of State, Office of the Geographer. It is based on We used the detailed 2017 version as stored in Google Earth Engine.


_Urban extents_ Methods used to generate the urban extent boundaries are based on the methods developed for the 2016 edition of the [Atlas of Urban Expansion](http://www.atlasofurbanexpansion.org/data) (AUE). Inputs used are the global database of city centroids developed by the AUE team and the BUILT-S built-up surface product from that [GHSL Data Package P2023](https://ghsl.jrc.ec.europa.eu/datasets.php), with a built-up thresholder percentage of 10percent or greater. Starting from the city centroid, the algorithm identifies urban built-up clusters of sufficient proximity to each other to generate an urban extent for each city.

_Vegetation_
(Add info about NDVI dataset.)

### Calculation


## CTY-7: Change in average height of urban buildings over time
### Overview
### Data sources
_Country boundaries_ The [Large Scale International Boundary](https://developers.google.com/earth-engine/datasets/catalog/USDOS_LSIB_2017) (LSIB), produced by the United States Department of State, Office of the Geographer. It is based on We used the detailed 2017 version as stored in Google Earth Engine.

_Urban extents_ Methods used to generate the urban extent boundaries are based on the methods developed for the 2016 edition of the [Atlas of Urban Expansion](http://www.atlasofurbanexpansion.org/data) (AUE). Inputs used are the global database of city centroids developed by the AUE team and the BUILT-S built-up surface product from that [GHSL Data Package P2023](https://ghsl.jrc.ec.europa.eu/datasets.php), with a built-up thresholder percentage of 10percent or greater. Starting from the city centroid, the algorithm identifies urban built-up clusters of sufficient proximity to each other to generate an urban extent for each city.

_Population_ [WorldPop](https://worldpop.org/)'s [100m Gridded dataset](https://developers.google.com/earth-engine/datasets/catalog/WorldPop_GP_100m_pop), which is based on national census data and machine-learning analysis of satellite imagery. We used the 2015 and 2020 data as stored in Google Earth Engine.

_Built-up area_ The Global Human Settlement Layer [GHS-BUILT-S](https://ghsl.jrc.ec.europa.eu/datasets.php#inline-nav-ghs_buV2023), which describe the area of built-up surfaces at a 10-meter resolution (Pesaresi and Politis 2023). Data are based on anaysis of Sentinel-2 satellite imagery.
### Calculation
### Limitations

## CTY-10: Level of air pollution in cities

## General limitations
* The urban-extent, population, and built-area, and emissions datasets are all based on automated analyses of satellite imagery. They are subject to unavoidable error due to limitations of machine-learning methods in general. The data here should be used only to identify trends and estimate magnitudes of trends. The exact values should not be relied on.

## References

European Union (EU). 2021. European Commission, Joint Research Centre (JRC), EDGAR (Emissions Database for Global Atmospheric Research) Community GHG database, comprising IEA-EDGAR CO2, EDGAR CH4, EDGAR N2O and EDGAR F-gases version 7.0 (2022).

Guzder-Williams B., E. Mackres, S. Angel, A.M. Blei, and P. Lamson-Hall. 2023. "Intra-urban land use maps for a global sample of cities from Sentinel-2 satellite imagery and computer vision." _Computers, Environment and Urban Systems_ 100: 101917. https://doi.org/10.1016/j.compenvurbsys.2022.101917.

Pesaresi M. and P. Politis. 2023. GHS-BUILT-S R2023A - GHS built-up surface grid, derived from Sentinel2 composite and Landsat, multitemporal (1975-2030) European Commission, Joint Research Centre (JRC)
PID:[ http://data.europa.eu/89h/9f06f36f-4b11-47ec-abb0-4f8b7b1d72ea](http://data.europa.eu/89h/9f06f36f-4b11-47ec-abb0-4f8b7b1d72ea), doi:[10.2905/9F06F36F-4B11-47EC-ABB0-4F8B7B1D72EA](https://doi.org/10.2905/9F06F36F-4B11-47EC-ABB0-4F8B7B1D72EA)