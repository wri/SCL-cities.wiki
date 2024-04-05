# SCL city indicators methodology

## CTY-1: Urban population density
### Indicator description
Number of persons residing per square meter in urban areas

### Data sources

_Country boundaries_ The [Large Scale International Boundary](https://developers.google.com/earth-engine/datasets/catalog/USDOS_LSIB_2017) (LSIB), produced by the United States Department of State, Office of the Geographer. We used the detailed 2017 version as stored in Google Earth Engine.

_Urban extents_ Methods used to generate the urban extent boundaries are based on the methods developed for the 2016 edition of the [Atlas of Urban Expansion](http://www.atlasofurbanexpansion.org/data) (AUE). Inputs used are the global database of city centroids developed by the AUE team and the BUILT-S built-up surface product from that [GHSL Data Package P2023](https://ghsl.jrc.ec.europa.eu/datasets.php), with a built-up threshold percentage of 10% or greater. Starting from the city centroid, the algorithm identifies urban built-up clusters of sufficient proximity to each other to generate an urban extent for each city. The code used for calculations is available in [this GitHub repository](https://github.com/wri/urban_extent/).

~_Population_ [WorldPop](https://worldpop.org/)'s [100m Gridded dataset](https://developers.google.com/earth-engine/datasets/catalog/WorldPop_GP_100m_pop), which is based on national census data and machine-learning analysis of satellite imagery. We used the 2010, 2015, and 2020 data as stored in Google Earth Engine.~

_Population_ The [GHS-POP R2023A](https://human-settlement.emergency.copernicus.eu/ghs_pop2023.php) gridded population dataset, which is based on census data and analysis of built-up area as reflected in [GHS-BUILT-S](https://human-settlement.emergency.copernicus.eu/ghs_buS2023.php). We used the 2000, 2010, 2015, and 2020 data.

### Calculation
1. We used the metropolitan areas identified in the urban extent dataset to generate a set of polygons that (1) do not overlap with each other and (2) do not cross international borders.
1. Do the following for each metropolitan area identified for each year in the urban extents dataset:
    1. Clip the population raster to the boundary of the urban extent.
    1. Sum the population values and pixel areas for all pixels within the boundary. Store the population and area values with the respective country. Values for partial pixels are proportional to the area of the portion of the pixel within the boundary.
1. For each country, sum the populations and areas across all urban extents. Report $\frac{\sum_{ui}{pop_{total}}}{\sum_{ui}{A_{total}}}$ where sums are over each urban extent $ui$ within the country.

Spatial subsetting and pixel-level calculations were performed simultaneously with calculation of CTY-5 in Google Earth Engine using [this script](https://github.com/wri/SCL-cities/blob/main/CTY-5_builtarea.ipynb).

### Limitations
* In order to align with [SDG indicator 11.3.1](https://sdgs.un.org/goals/goal11), this indicator is expressed as a quotient of rates. A positive value of this indicator might indicate growth of both built-up area and population, but it might also indicate shrinkage of both. We do not expect built-up area to shrink over time, but please be aware of the possibility.
* A positive large quotient can be large because its dividend is large or because its divisor is small. Because of this ambiguity, comparisons of this indicator between different countries should only be made with caution.

## CTY-3: Share of urban area in slums or informal settlements

### Indicator description
Percent of urban land that was informal settlement in the year of interest

### Data sources
_Country boundaries_ The [Large Scale International Boundary](https://developers.google.com/earth-engine/datasets/catalog/USDOS_LSIB_2017) (LSIB), produced by the United States Department of State, Office of the Geographer. We used the detailed 2017 version as stored in Google Earth Engine.

_Urban extents_ Methods used to generate the urban extent boundaries are based on the methods developed for the 2016 edition of the [Atlas of Urban Expansion](http://www.atlasofurbanexpansion.org/data) (AUE). Inputs used are the global database of city centroids developed by the AUE team and the BUILT-S built-up surface product from that [GHSL Data Package P2023](https://ghsl.jrc.ec.europa.eu/datasets.php), with a built-up threshold percentage of 10% or greater. Starting from the city centroid, the algorithm identifies urban built-up clusters of sufficient proximity to each other to generate an urban extent for each city. The code used for calculations is available in [this GitHub repository](https://github.com/wri/urban_extent/).

_Informality_ Informal areas are those classified as _informal subdivision_ or _atomistic subdivision_ in the Intraurban Land Use dataset (Guzder-Williams et al. 2023). Classification is based on machine-learning analysis of visual characteristics and spatial arrangement of built structures in Sentinel-2 satellite imagery of 4000+ cities worldwide with population exceeding 100,000. Spatial resolution is 5 meters. Atomistic-subdivision areas are those whose residential development seems to have occurred before formal planning was established. Some of these areas might currently receive formal services. Informal-subdivision areas appear to exist without formal planning or services. Areas known to be informal are sometimes classified as atomistic and sometimes as informal, so we include both as informal here.

### Calculation
We calculated this indicator as follows:
1. We used the metropolitan areas identified in the urban extent dataset to generate a set of polygons that (1) do not overlap with each other and (2) do not cross international borders.
1. Do the following for each metropolitan area identified in the urban extents dataset:
1. Create an informality map by reclassifying the intraurban land use map such that the _atomistic subdivision_ and _informal subdivision_ classes are classified as _informal_
    1. Clip the informality map to the boundary of the urban extent
    1. Calculate the area classified as informal within the urban extent, and calculate total area within the urban extent
1. Sum informal areas and total areas across all urban extents, and store these values with their respective countries
1. For each country, sum the informal areas and the total areas across urban extents, and report $\frac{\sum_{ui}{A_{informal}}}{\sum_{ui}{A_{total}}}$ where sums are over each urban extent $ui$ within the country

Spatial subsetting and pixel-level calculations were performed simultaneously with calculation of CTY-1 in Google Earth Engine using [this script](https://github.com/wri/SCL-cities/blob/main/CTY-3_informalarea.ipynb).

### Limitations
* Accuracy is limited by the accuracy and precision of the component datasets
* Even some areas classified by the Intraurban Land Use dataset as _atomistic subdivision_ might receive formal services

## CTY-4: Urban GHG emissions per capita

### Indicator description
Tonnes of greenhouse gas, as CO<sub>2</sub>-equivalent, emitted per capita from urban areas in the year of interest

### Data sources
_Country boundaries_ The [Large Scale International Boundary](https://developers.google.com/earth-engine/datasets/catalog/USDOS_LSIB_2017) (LSIB), produced by the United States Department of State, Office of the Geographer. We used the detailed 2017 version as stored in Google Earth Engine.

_Urban extents_ Methods used to generate the urban extent boundaries are based on the methods developed for the 2016 edition of the [Atlas of Urban Expansion](http://www.atlasofurbanexpansion.org/data) (AUE). Inputs used are the global database of city centroids developed by the AUE team and the BUILT-S built-up surface product from that [GHSL Data Package P2023](https://ghsl.jrc.ec.europa.eu/datasets.php), with a built-up thresholde percentage of 10% or greater. Starting from the city centroid, the algorithm identifies urban built-up clusters of sufficient proximity to each other to generate an urban extent for each city. The code used for calculations is available in [this GitHub repository](https://github.com/wri/urban_extent/).

~_Population_ [WorldPop](https://worldpop.org/)'s [100m Gridded dataset](https://developers.google.com/earth-engine/datasets/catalog/WorldPop_GP_100m_pop), which is based on national census data and machine-learning analysis of satellite imagery. We used the 2010, 2015, and 2020 data as stored in Google Earth Engine.~

_Population_ The [GHS-POP R2023A](https://human-settlement.emergency.copernicus.eu/ghs_pop2023.php) gridded population dataset, which is based on census data and analysis of built-up area as reflected in [GHS-BUILT-S](https://human-settlement.emergency.copernicus.eu/ghs_buS2023.php). We used the 2000, 2010, 2015, and 2020 data.

_GHG emissions_ [EDGAR](https://edgar.jrc.ec.europa.eu/), a project of the European Commission, Joint Research Centre, provides annual emissions data as global rasters with 0.1 degree spatial resolution (EU 2021). Emission data are provided for carbon dioxide (disaggregated into short-cycle organic and all sources excluding short-cycle organic), methane, and nitrous oxide. (The short-term organic carbon cycle is the carbon cycle that involves the life cycles of living organisms, as opposed to carbon in fossil fuels and inorganic processes.)

### Calculation
We calculated this indicator as follows:
1. We used the metropolitan areas identified in the urban extent dataset to generate a set of polygons that (1) do not overlap with each other and (2) do not cross international borders.
1. Do the following for each metropolitan area identified for each year in the urban extents dataset:
    1. Clip the GHG emissions raster and the population raster to the boundary of the urban extent
    1. Sum the emissions for each GHG species and store the value with the respective country
    1. Sum the population and store the value with the respective country
1. For each country, sum the emissions of each GHG species, and convert to CO<sub2</sub>-equivalent (CO<sub>2</sub>e) using the 100-year global warming potential (GWP<sub>100</sub>) according to the table below
1. For each country, report $\frac{\sum_{ui}{CO_2e}}{\sum_{ui}{pop}}$ where sums are over each urban extent $ui$ within the country

| GHG species |  GWP<sub>100</sub> | GWP source |
|------|------------|----------------|
| Methane (CH<sub>4</sub>) | 28 | [IPCC AR5](https://www.ipcc.ch/site/assets/uploads/2018/02/WG1AR5_Chapter08_FINAL.pdf)  Table 8.A.1 |
| Carbon dioxide (CO<sub>2</sub>) | 1 | definition of GWP |
| Nitrous oxide (N<sub>2</sub>O) | 273 | [IPCC AR5](https://www.ipcc.ch)  |

Further methodological context is provided in Mackres et al. (2023). Spatial subsetting and pixel-level calculations were performed in Google Earth Engine using [this script](https://github.com/wri/SCL-cities/blob/main/CTY-4_GHGemissions.ipynb).

### Limitations
* Accuracy is limited by the accuracy and precision of the component datasets.
* Different GHG species have different lifetimes and energy-absorption behaviors. Using a 100-year GWP to express all emissions in terms of CO<sub>2</sub>e obscures these differences.


~## CTY-5: Outward expansion of built-up area over time
### Indicator description
Rate of horizontal expansion of built-up areas in urban regions, divided by rate of population growth in urban regions, where rate is over the periods 2000-2005, 2005-2010, 2010-2015, and 2015-2020. Positive values greater than 1 may indicate built-up areal expansion occurring faster than population growth, while positive values smaller than 1 may indicate slower built-up expansion compared to population growth.

### Data sources

_Country boundaries_ The [Large Scale International Boundary](https://developers.google.com/earth-engine/datasets/catalog/USDOS_LSIB_2017) (LSIB), produced by the United States Department of State, Office of the Geographer. We used the detailed 2017 version as stored in Google Earth Engine.

_Urban extents_ Methods used to generate the urban extent boundaries are based on the methods developed for the 2016 edition of the [Atlas of Urban Expansion](http://www.atlasofurbanexpansion.org/data) (AUE). Inputs used are the global database of city centroids developed by the AUE team and the BUILT-S built-up surface product from that [GHSL Data Package P2023](https://ghsl.jrc.ec.europa.eu/datasets.php), with a built-up threshold percentage of 10% or greater. Starting from the city centroid, the algorithm identifies urban built-up clusters of sufficient proximity to each other to generate an urban extent for each city. The code used for calculations is available in [this GitHub repository](https://github.com/wri/urban_extent/).

_Built-up area_ The Global Human Settlement Layer [GHS-BUILT-S](https://ghsl.jrc.ec.europa.eu/datasets.php#inline-nav-ghs_buS2023), which describe the area of built-up surfaces at a 10-meter resolution (Pesaresi and Politis 2023). Data are based on analysis of Sentinel-2 satellite imagery.

_Population_ The [GHS-POP R2023A](https://human-settlement.emergency.copernicus.eu/ghs_pop2023.php) gridded population dataset, which is based on census data and analysis of built-up area as reflected in GHS-BUILT-S. We used the 2000, 2010, 2015, and 2020 data.


### Calculation
1. We used the metropolitan areas identified in the urban extent dataset to generate a set of polygons that (1) do not overlap with each other and (2) do not cross international borders.
1. Do the following for each metropolitan area identified for each interval between _year1_ and _year2_ (for example, between 2015 and 2020) in the urban extents dataset:
    1. Clip the _year1_ and _year2_ built-up area rasters and the _year1_ and _year2_ population rasters to the boundary of the urban extent for _year1_ and _year2_ respectively.
    1. Store the area and population values for each year with the respective country
1. For each country, sum the areas and the populations across all urban extents
1. Find the rate of built-up area expansion as $\frac{\sum_{ui}{A_{year2}} - \sum_{ui}{A_{year1}}}{\sum_{ui}{A_{year1}}}$ and the rate of population growth as $\frac{\sum_{ui}{pop_{year2}} - \sum_{ui}{pop_{year1}}}{\sum_{ui}{pop_{year1}}}$, where $A_{year}$ and $pop_{year}$ are total built-up area and total population in year $year$, respectively and sums are over each urban extent $ui$ within the country.

Spatial subsetting and pixel-level calculations were performed in Google Earth Engine using [this script](https://github.com/wri/SCL-cities/blob/main/CTY-5_builtarea.ipynb).

### Limitations
* In order to align with [SDG indicator 11.3.1](https://sdgs.un.org/goals/goal11), this indicator is expressed as a quotient of rates. A positive value of this indicator might indicate growth of both built-up area and population, but it might also indicate shrinkage of both. We do not expect built-up area to shrink over time, but please be aware of the possibility.
* A positive large quotient can be large because its dividend is large or because its divisor is small. Because of this ambiguity, comparisons of this indicator between different countries should only be made with caution.~

##CTY-5.2: Rate of change of land consumption per person

### Indicator description
Land consumption per person $C$ is the ratio of land area to the population. It is the reciprocal of population density. This indicator is the rate of change of the exponential growth rates of $C$ between the years of interest. We calculate this indicator based on built-up land.

### Data sources

_Country boundaries_ The [Large Scale International Boundary](https://developers.google.com/earth-engine/datasets/catalog/USDOS_LSIB_2017) (LSIB), produced by the United States Department of State, Office of the Geographer. We used the detailed 2017 version as stored in Google Earth Engine.

_Urban extents_ Methods used to generate the urban extent boundaries are based on the methods developed for the 2016 edition of the [Atlas of Urban Expansion](http://www.atlasofurbanexpansion.org/data) (AUE). Inputs used are the global database of city centroids developed by the AUE team and the BUILT-S built-up surface product from that [GHSL Data Package P2023](https://ghsl.jrc.ec.europa.eu/datasets.php), with a built-up threshold percentage of 10% or greater. Starting from the city centroid, the algorithm identifies urban built-up clusters of sufficient proximity to each other to generate an urban extent for each city. The code used for calculations is available in [this GitHub repository](https://github.com/wri/urban_extent/).

_Built-up area_ The Global Human Settlement Layer [GHS-BUILT-S](https://ghsl.jrc.ec.europa.eu/datasets.php#inline-nav-ghs_buS2023), which describe the area of built-up surfaces at a 10-meter resolution (Pesaresi and Politis 2023). Data are based on analysis of Sentinel-2 satellite imagery.

_Population_ The [GHS-POP R2023A](https://human-settlement.emergency.copernicus.eu/ghs_pop2023.php) gridded population dataset, which is based on census data and analysis of built-up area as reflected in GHS-BUILT-S. We used the 2000, 2010, 2015, and 2020 data.


### Calculation
1. We used the metropolitan areas identified in the urban extent dataset to generate a set of polygons that (1) do not overlap with each other and (2) do not cross international borders.
1. Do the following for each metropolitan area identified for each interval between _year1_ and _year2_ (for example, between 2015 and 2020) in the urban extents dataset:
    1. Clip the _year1_ and _year2_ built-up area rasters and the _year1_ and _year2_ population rasters to the boundary of the urban extent for _year1_ and _year2_ respectively.
    1. Store the area and population values for each year with the respective country
1. For each country, sum the built-up areas and the populations across all urban extents
1. Find the land consumption per person $C = frac{A}{P}$ where $A$ is the sum of a country's built-up area and $P$ is population.
1. For years $y_1$ and $y_2$ with $y_2 > y_1$, calculate the indicator as $\Delta C = \frac{\ln (\frac{C_2}{C_1})}{y_2 - y_1}$.

Spatial subsetting and pixel-level calculations were performed in Google Earth Engine using [this script](https://github.com/wri/SCL-cities/blob/main/CTY-5_builtarea.ipynb).



~## CTY-6: Vegetated area within metropolitan boundaries

### Indicator description
Fraction (ranging from 0 to 1) of a country's urban areas that is vegetated

### Data sources

_Country boundaries_ The [Large Scale International Boundary](https://developers.google.com/earth-engine/datasets/catalog/USDOS_LSIB_2017) (LSIB), produced by the United States Department of State, Office of the Geographer. We used the detailed 2017 version as stored in Google Earth Engine.

_Urban extents_ Methods used to generate the urban extent boundaries are based on the methods developed for the 2016 edition of the [Atlas of Urban Expansion](http://www.atlasofurbanexpansion.org/data) (AUE). Inputs used are the global database of city centroids developed by the AUE team and the BUILT-S built-up surface product from that [GHSL Data Package P2023](https://ghsl.jrc.ec.europa.eu/datasets.php), with a built-up threshold percentage of 10% or greater. Starting from the city centroid, the algorithm identifies urban built-up clusters of sufficient proximity to each other to generate an urban extent for each city. The code used for calculations is available in [this GitHub repository](https://github.com/wri/urban_extent/).

_Vegetation_ We calculated fractional vegetative cover $f_c$, a commonly used vegetation index used to estimate the fraction of land that is covered in living vegetation (Gao et al. 2020). We used the linear formulation of $f_c$ which appears as Equation 6 in Gao et al. (2020): $f_c = \frac{NDVI_{obs} - NDVI_{bare}}{NDVI_{dense} - NDVI_{bare}}$ where $NDVI_{obs}$ is observed NDVI, $NDVI_{bare}$ is the NDVI of bare soil, and $NDVI_{dense}$ is the NDVI of dense vegetation. NDVI is normalized difference vegetation index, a widely used index of photosynthetic light absorption. For $NDVI_{obs}$ we used the annual maximum value of the [MOD13Q1 V6.1](https://developers.google.com/earth-engine/datasets/catalog/MODIS_061_MOD13Q1#description) NDVI product, which is derived from [Terra MODIS data](https://ladsweb.modaps.eosdis.nasa.gov/filespec/MODIS/61/MOD13A2) and stored in Google Earth Engine. These data have spatial resolution of 250 meters. We used $NDVI_{dense} = 0.86$ and $NDVI_{dense} = 0.05$, as estimated in Ge et al. (2008) using observed NDVI values for dense forest in Congo for desert in northern Kenya as empirical standards.

### Calculation
1. We used the metropolitan areas identified in the urban extent dataset to generate a set of polygons that (1) do not overlap with each other and (2) do not cross international borders.
1. We calculate each pixel's NDVI as that pixel's maximum NDVI in the year of interest.
1. Do the following for each metropolitan area identified for each year in the urban extents dataset:
    1. Clip the NDVI raster to the boundary of the urban extent
    1. For each pixel within the boundary, apply the year's largest NDVI value and apply it to the above formula for $f_c$.
    1. If $f_c < 0$, set $f_c = 0$. If $f_c > 1$, set $f_c = 1$.
1. For each country, report the average $f_c$ across all urban extents, weighted by each urban extent's area.

Spatial subsetting and pixel-level calculations were performed in Google Earth Engine using [this script](https://github.com/wri/SCL-cities/blob/main/CTY-6_vegetated-fraction.ipynb).~



## CTY-10: Level of air pollution in cities

### Indicator description
Population-averaged number of days on which concentrations in urban areas of any of six major outdoor pollutants exceeded WHO outdoor air quality guidelines

### Data

_Country boundaries_ The [Large Scale International Boundary](https://developers.google.com/earth-engine/datasets/catalog/USDOS_LSIB_2017) (LSIB), produced by the United States Department of State, Office of the Geographer. We used the detailed 2017 version as stored in Google Earth Engine.

_Urban extents_ Methods used to generate the urban extent boundaries are based on the methods developed for the 2016 edition of the [Atlas of Urban Expansion](http://www.atlasofurbanexpansion.org/data) (AUE). Inputs used are the global database of city centroids developed by the AUE team and the BUILT-S built-up surface product from that [GHSL Data Package P2023](https://ghsl.jrc.ec.europa.eu/datasets.php), with a built-up threshold percentage of 10% or greater. Starting from the city centroid, the algorithm identifies urban built-up clusters of sufficient proximity to each other to generate an urban extent for each city. The code used for calculations is available in [this GitHub repository](https://github.com/wri/urban_extent/).

~_Population_ [WorldPop](https://worldpop.org/)'s [100m Gridded dataset](https://developers.google.com/earth-engine/datasets/catalog/WorldPop_GP_100m_pop), which is based on national census data and machine-learning analysis of satellite imagery. We used the 2010, 2015, and 2020 data as stored in Google Earth Engine.~

_Population_ The [GHS-POP R2023A](https://human-settlement.emergency.copernicus.eu/ghs_pop2023.php) gridded population dataset, which is based on census data and analysis of built-up area as reflected in [GHS-BUILT-S](https://human-settlement.emergency.copernicus.eu/ghs_buS2023.php). We used the 2000, 2010, 2015, and 2020 data.

_Air pollutant concentrations_ [ECMWF Atmospheric Composition Reanalysis 4 (CAMS EAC4)](https://ads.atmosphere.copernicus.eu/cdsapp#!/dataset/cams-global-reanalysis-eac4?tab=overview) provides model- and satellite-based estimates of gas concentrations and a number of meteorological variables as a gridded dataset with global coverage at 0.75 degrees (approx. 80 km) spatial resolution. Data are available at a 3-hour temporal resolution and are regularly updated. We obtained data for surface-level nitrogen dioxide (NO<sub>2</sub>), sulfur dioxide (SO<sub>2</sub>), carbon monoxide (CO), ozone (O<sub>3</sub>), coarse particulate matter (PM<sub>10</sub>), and fine particulate matter (PM<sub>2.5</sub>).

### Calculation

#### Pollutant concentrations

CAMS EAC4 reports concentrations for PM<sub>10</sub> and PM<sub>2.5</sub> in kg-m<sup>-3</sup>, but for NO<sub>2</sub>, SO<sub>2</sub>, CO, O<sub>3</sub> it reports mass mixing ratios (MMR) in kg-kg<sup>-1</sup>. To convert MMR to concentrations, we used this formula:

$conc = mmr \frac{P}{RT}$

where $conc$ is concentration in kg-m<sup>-3</sup>, $mmr$ is mass mixing ratio in kg-kg<sup>-1</sup>, $P$ is pressure in Pascals, $T$ is temperature in Kelvins, and $R$ is the gas constant 287.058 J-kg<sup>-1</sup>K<sup>-1</sup> for air.

We multiplied concentrations in kg-m<sup>-3</sup> by 10<sup>9</sup> to convert to micrograms per cubic meter, in order to align with the units used by WHO.

#### Exceedance days

For all pollutants except O<sub>3</sub>, we used resampled the three-hourly concentration data to obtain daily averages. We compared daily averages to the WHO standards below and stored the number of threshold-exceedance days for the year of interest. The standard for O<sub>3</sub> is expressed in terms of an 8-hour window, so we first resampled the three-hourly ozone concentration data to the eight-hour windows 0:00-8:00, 8:00-16:00, and 16:00-0:00. We then found the maximum concentration among the three windows to obtain a peak daily concentration--which we then compared to the WHO standard. The number of exceedance days is the number of days in the year of interest during which the daily concentration (or peak eight-hour concentration for O<sub>3</sub> was greater than or equal to the [World Health Organization's 2021 standard](https://www.who.int/publications/i/item/9789240034228) for each pollutant.

The indicator is based on exceedance days for _any_ of the six pollutants.

(Python code for concentration and exceedance-day calculations is available at [https://github.com/wri/SCL-cities/blob/main/generate_exceedance-days-raster.ipynb](https://github.com/wri/SCL-cities/blob/main/generate_exceedance-days-raster.ipynb).)

| Pollutant species | WHO threshold |
|-------------|-------------|
| Nitrogen dioxide (NO<sub>2</sub>) | 25 µg/m<sup>3</sup> 24-hour average |
| Sulfur dioxide (SO<sub>2</sub>) | 40 µg/m<sup>3</sup> 24-hour average |
| Ozone (O<sub>3</sub>) | 100 µg/m<sup>3</sup> 8-hour average |
| Carbon monoxide (CO) | 4 mg/m<sup>3</sup> 24-hour average |
| Fine particulate matter (PM<sub>2.5</sub>) | 15 µg/m<sup>3</sup> 24-hour average |
| Coarse particulate matter (PM<sub>10</sub>) | 45 µg/m<sup>3</sup> 24-hour average |

#### Indicator calculation
We calculated this indicator as follows:
1. We used the metropolitan areas identified in the urban extent dataset to generate a set of polygons that (1) do not overlap with each other and (2) do not cross international borders.
1. Do the following for each metropolitan area identified for each year in the urban extents dataset:
    1. Clip the population raster to the boundary of the urban extent.
    1. For each population pixel within the boundary, sum the product of per-pixel population and the number of exceedance days for that pixel. Also sum per-pixel population within the boundary. Population values for partial pixels are proportional to the area of the portion of the pixel within the boundary.
1. For each country, sum the the values of the exceedance-day population product, and also the population values. Report $\frac{\sum_{ui}{ED \cdot pop}}{\sum_{ui}{pop}}$ $ED$ is the number of exceedance days and sums are over each urban extent $ui$ within the country

Further methodological context is provided in Mackres et al. (2023). Spatial subsetting and pixel-level calculations were performed in Google Earth Engine using [this script](https://github.com/wri/SCL-cities/blob/main/CTY-11_urbanheatislandindex.ipynb).



## CTY-11: Urban heat in cities
### Indicator description
Population-averaged summer daytime and nighttime urban heat island index (UHI) within urban areas. The units of UHI are degrees Celsius. UHI can be interpreted as a temperature difference between built-up areas and non-builtup areas, with positive values corresponding to a more extreme urban heat island effect.

### Data sources
_Country boundaries_ The [Large Scale International Boundary](https://developers.google.com/earth-engine/datasets/catalog/USDOS_LSIB_2017) (LSIB), produced by the United States Department of State, Office of the Geographer. We used the detailed 2017 version as stored in Google Earth Engine.

_Urban extents_ Methods used to generate the urban extent boundaries are based on the methods developed for the 2016 edition of the [Atlas of Urban Expansion](http://www.atlasofurbanexpansion.org/data) (AUE). Inputs used are the global database of city centroids developed by the AUE team and the BUILT-S built-up surface product from that [GHSL Data Package P2023](https://ghsl.jrc.ec.europa.eu/datasets.php), with a built-up threshold percentage of 10% or greater. Starting from the city centroid, the algorithm identifies urban built-up clusters of sufficient proximity to each other to generate an urban extent for each city. The code used for calculations is available in [this GitHub repository](https://github.com/wri/urban_extent/).

_Urban heat island intensity_ We use the Global Surface Urban Heat Island Intensity dataset calculated by the [Yale Center for Earth Observation](https://yceo.yale.edu/) using the method described in Chakraborty and Lee (2019). Urban heat island intensity (UHI) calculated by this method is the positive temperature difference between urban areas and their adjacent rural areas. We use the 2010, 2015, and 2020 version 5 data, which is based on land cover data from the European Space Agency Climate Change Initiative and is provided at a spatial resolution of 300 meters. We use summertime values in order to detect heat extremes. We provide nighttime values, because of the importance of nighttime heat to public health (e.g. Siddiqui et al. 2021).

_Population_ The [GHS-POP R2023A](https://human-settlement.emergency.copernicus.eu/ghs_pop2023.php) gridded population dataset, which is based on census data and analysis of built-up area as reflected in [GHS-BUILT-S](https://human-settlement.emergency.copernicus.eu/ghs_buS2023.php). We used the 2000, 2010, 2015, and 2020 data.

### Calculation
We calculated this indicator as follows:
1. We used the metropolitan areas identified in the urban extent dataset to generate a set of polygons that (1) do not overlap with each other and (2) do not cross international borders.
1. Do the following for each metropolitan area for each year identified in the urban extents dataset:
    1. Clip the UHI raster to the boundary of the urban extent.
    1. For each population pixel within the boundary, sum the product of per-pixel population and UHI for that pixel. Also sum per-pixel population within the boundary. Population values for partial pixels are proportional to the area of the portion of the pixel within the boundary.
1. For each country, sum the the values of the UHI-population product, and also the population values. Report $\frac{\sum_{ui}{UHI \cdot pop}}{\sum_{ui}{pop}}$ where sums are over each urban extent $ui$ within the country

Spatial subsetting and pixel-level calculations were performed in Google Earth Engine using [this script](https://github.com/wri/SCL-cities/blob/main/CTY-11_urbanheatislandindex.ipynb).

### Limitations
* Accuracy is limited by the accuracy and precision of the component datasets.
* The connections between UHI and air temperature, infrastructure performance, thermal comfort, and public health are complex and incompletely understood. This indicator should not be understood as a direct indicator of the impacts of heat.
* The urban areas used to calculate the Yale UHI dataset overlaps with, but is different from, those used in the urban-extents dataset. Where the urban-extents dataset identifies an area that is not covered by the UHI dataset, that area is not included in our analysis. In countries in which there are no UHI data, we report _no data_.

## General limitations
* All datasets used here are based on automated analyses of satellite imagery. They are subject to unavoidable error due to limitations of machine-learning methods in general. The data here should be used only to identify trends and estimate magnitudes of trends. The exact values should not be relied on.


## References

Chakraborty, T. and  X. Lee. 2019. "A simplified urban-extent algorithm to characterize surface urban heat islands on a global scale and examine vegetation control on their spatiotemporal variability." _International Journal of Applied Earth Observation and Geoinformation_ 74: 269-280. [https://doi.org/10.1016/j.jag.2018.09.015](https://doi.org/10.1016/j.jag.2018.09.015).

European Union (EU). 2021. European Commission, Joint Research Centre (JRC), EDGAR (Emissions Database for Global Atmospheric Research) Community GHG database, comprising IEA-EDGAR CO2, EDGAR CH4, EDGAR N2O and EDGAR F-gases version 7.0 (2022).

Gao, L., Wang, X., Johnson, B.A., Tian, Q., Wang, Y., Verrelst, J., Mu, X. and Gu, X., 2020. Remote sensing algorithms for estimation of fractional vegetation cover using pure vegetation index values: A review. ISPRS Journal of Photogrammetry and Remote Sensing, 159, pp.364-377.

Ge, J., Qi, J. and Lofgren, B., 2008. Use of vegetation properties from EOS observations for land‐climate modeling in East Africa. Journal of Geophysical Research: Atmospheres, 113(D15).

Guzder-Williams B., E. Mackres, S. Angel, A.M. Blei, and P. Lamson-Hall. 2023. "Intra-urban land use maps for a global sample of cities from Sentinel-2 satellite imagery and computer vision." _Computers, Environment and Urban Systems_ 100: 101917. [https://doi.org/10.1016/j.compenvurbsys.2022.101917](https://doi.org/10.1016/j.compenvurbsys.2022.101917).

Mackres, E., S. Shabou, and T. Wong. 2023. “Calculating indicators from global geospatial data sets for benchmarking and tracking change in the urban environment.” Technical Note. Washington, DC: World Resources Institute. [https://doi.org/10.46830/writn.22.00123](https://doi.org/10.46830/writn.22.00123).

Pesaresi M. and P. Politis. 2023. GHS-BUILT-S R2023A - GHS built-up surface grid, derived from Sentinel2 composite and Landsat, multitemporal (1975-2030) European Commission, Joint Research Centre (JRC)
PID:[ http://data.europa.eu/89h/9f06f36f-4b11-47ec-abb0-4f8b7b1d72ea](http://data.europa.eu/89h/9f06f36f-4b11-47ec-abb0-4f8b7b1d72ea), doi:[10.2905/9F06F36F-4B11-47EC-ABB0-4F8B7B1D72EA](https://doi.org/10.2905/9F06F36F-4B11-47EC-ABB0-4F8B7B1D72EA)

Siddiqui A., G. Kushwaha, B. Nikam, S.K. Srivastav, A. Shelar, and P. Kumar. 2021. "Analysing the day/night seasonal and annual changes and trends in land surface temperature and surface urban heat island intensity (SUHII) for Indian cities." _Sustainable Cities and Society_ 75: 103374. [https://doi.org/10.1016/j.scs.2021.103374](https://doi.org/10.1016/j.scs.2021.103374).