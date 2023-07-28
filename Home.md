# SCL city indicators methodology

## Vegetated area within metropolitan boundaries
### Overview

### Data sources
#### Metropolitan boundaries
(Add info about Urban Extent dataset.)
#### Vegetation
We used the 2020 [ESA WorldCover](https://developers.google.com/earth-engine/datasets/catalog/ESA_WorldCover_v100) v100 vegetation-classification dataset to identify vegetated land. WorldCover classifies each 10m-by-10m parcel of the earth's surface into one of eleven classes. We included these classes as vegetated areas: _tree cover_, _shrubland_, _grassland_, _cropland_, _herbaceous wetland_, _mangroves_, and _moss and lichen_. We excluded these classes: _built-up_, _bare / sparse vegetation_, _snow and ice_, and _permanent water bodies_.
### Calculation
For each country, we calculated this indicator as:

$$ \sum_u{A_{veg} / A_{total}} $$
 
For each urban area defined in the Urban Extents dataset, we calculated the area of land classified as vegetated and the total area. For each country, we summed the vegetated area over all of the country's urban extents, and we also summed the total areas of the urban extents. The indicator is the quotient A<sub>veg</sub> ÷ A<sub>total</sub>.
### Limitations

## Outward expansion of built-up area over time
### Overview
### Data sources
#### Metropolitan boundaries
#### Built-up area
#### Population
### Calculation
### Limitations

## Change in average height of urban buildings over time
### Overview
### Data sources
#### Metropolitan boundaries
#### Built-up volume area
#### Population
### Calculation
### Limitations

## Urban GHG emissions per capita
### Overview
### Data sources
#### Metropolitan boundaries
#### GHG emissions
#### Population
### Calculation
### Limitations