# SCL city indicators methodology

## Vegetated area within metropolitan boundaries
### Overview

### Data sources
#### Metropolitan boundaries
(Add info about Urban Extent dataset.)
#### Vegetation
We used the 2020 [ESA WorldCover](https://developers.google.com/earth-engine/datasets/catalog/ESA_WorldCover_v100) v100 vegetation-classification dataset to identify vegetated land. WorldCover classifies each 10m-by-10m parcel of the earth's surface into one of eleven classes. We included these classes as vegetated areas: _tree cover_, _shrubland_, _grassland_, _cropland_, _herbaceous wetland_, _mangroves_, and _moss and lichen_. We excluded these classes: _built-up_, _bare / sparse vegetation_, _snow and ice_, and _permanent water bodies_.
### Calculation
For each country, we calculated this indicator as...

$$ \sum_u{vegarea_u} / \sum_u{totalarea_u} $$
 
or the vegetated area summed over all the country's urban extents, divided by the total area summed over all urban extents. Area calculations were carried out in Google Earth Engine.
### Limitations

* WorldCover vegetation classification is based on machine-learning analysis of satellite imagery. It is subject to error due to misclassification, as well as limited spatial and temporal resolution.
* We included cropland as vegetated land. Croplands function similarly to naturally vegetated lands in some respects--for example, in flood mitigation and in providing hospitable habitat for some bird, insects, and small mammals. However, croplands are often subject to intensive mechanical and chemical treatments and are often not vegetated at all.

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