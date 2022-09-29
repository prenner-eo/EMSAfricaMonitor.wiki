# Welcome to the EMSAfricaMonitor
The **EMSAfricaMonitor** aims to provide easy-to-understand information for **decision-making** ranging from **academic to governmental** levels. This **open-source** tool offers you the possibility to analyze time series metrics derived from multi-temporal Sentinel data. You can calculate indices, investigate monthly composites, import additional data sets and learn about new remote sensing products that are relevant to your area of interest.
***
### What do you get using the EMSAfrica Monitor?
* Useful indices to display different environmental characteristics over time:
  * Visible Light
  * Agriculture
  * Plant Health
  * Burned Areas
  * Vegetation Moisture
  * Bare Soil Adjusted Vegetation
  * Bare Soil
* A downloadable plot displaying multi-temporal spectra.
* Additional products to view:
  * [Digital Mapping Camera (DMC) DSM & DTM, Kruger National Park, South Africa - 1m](https://koedoe.co.za/index.php/koedoe/article/view/1679/2919)
  * [Landcover 2020 (ESA World Cover) - 10m](https://worldcover2020.esa.int/)
  * [Tree Cover 2020 - 250m](https://modis.gsfc.nasa.gov/data/dataprod/mod44.php)
  * [Ecoregions 2017 (RESOLVE)](https://www.resolve.ngo/blog/Announcing-the-Release-of-Ecoregion-Snapshots.htm)
  * [World Settlement Footprint 2015 - 10m](https://www.dlr.de/blogs/en/all-blog-posts/world-settlement-footprint-where-do-humans-live.aspx)
  * [SRTM Digital Elevation Model 2000 (NASA) - 30m](https://cmr.earthdata.nasa.gov/search/concepts/C1000000240-LPDAAC_ECS.html)
***
### How to use the EMSAfrica Monitor?
* Click on the map to define your point of interest. ![#FFFF00](https://via.placeholder.com/15/FFFF00/FFFF00.png) `Add Point (Map)`
* Define the years you are interested in. Please note that data from 2019 onwards is available for South Africa!
![#E7FFD6](https://via.placeholder.com/15/E7FFD6/E7FFD6.png) `Select duration of interest`
* Choose an index from the list: ![#CCF2B3](https://via.placeholder.com/15/CCF2B3/CCF2B3.png) `Choose an index from the list`
* You can also view EMSAfrica products and external datasets. ![#9FD17D](https://via.placeholder.com/15/9FD17D/9FD17D.png) `Data View`
***
### Indices and Composite
| Information   | Scientific Index | Explanation                                               | Source |
|:-------------:|:----------------:| --------------------------------------------------------- | ------ |
| Visible Light | Red-Green-Blue | The true color or ‘RGB’ composite uses visible light bands red, green and blue in a combination, resulting in a naturally colored image. This composite represents a good representation of the Earth as humans would see it naturally. | | |
| Agriculture | SWIR-NIR-Blue | The agriculture band combination uses SWIR-1 (B11), near-infrared (B8), and blue (B2). It’s mostly used to monitor the health of crops because of how it uses short-wave and near-infrared. Both these bands are particularly good at highlighting dense vegetation that appears as dark green. | | [GISGeography](https://gisgeography.com/sentinel-2-bands-combinations/) |
| Plant Health | Normalized Difference Vegetation Index (NDVI) | The Normalized Difference Vegetation Index (NDVI) is used to separate states of vegetation health. As greater chlorophyll content (greater NDVI value) leads to increased reflection of near-infrared (NIR) and green wavelengths, the NDVI can monitor important parameters such as water stress in plants. ![Equation](https://latex.codecogs.com/png.image?\inline&space;\huge&space;\dpi{300}\bg{white}NDVI=\frac{(NIR-Red)}{(NIR&plus;Red)}) | |
| Burnt Areas | Normalized Burn Ratio (NBR) | The NBR is used to identify burned areas and provide a measure of burn severity. It is calculated as a ratio between the NIR and SWIR values. ![Equation](https://latex.codecogs.com/png.image?\inline&space;\huge&space;\dpi{300}\bg{white}NBR=\frac{NIR-SWIR}{NIR&plus;SWIR}) | [USGS](https://www.usgs.gov/landsat-missions/landsat-normalized-burn-ratio) | 
| Vegetation Moisture | Normalized Difference Moisture Index (NDMI) | The NDMI is sensitive to moisture levels in vegetation. It is used to monitor droughts as well as monitor fuel levels in fire-prone areas. It uses NIR and SWIR bands to create a ratio designed to mitigate illumination and atmospheric effects. ![Equation](https://latex.codecogs.com/png.image?\inline&space;\huge&space;\dpi{300}\bg{white}NDMI=\frac{NIR2-SWIR1}{NIR2&plus;SWIR1}) | |
| Bare Soil Adjusted Vegetation | Modified Soil-Adjusted Vegetation Index (MSAVI) | The MSAVI is an index designed to provide accurate data due to low vegetation or a lack of chlorophyll in the plants. It reduces the effect of the soil on the calculation of vegetation density in the field. ![Equation](https://latex.codecogs.com/png.image?\inline&space;\huge&space;\dpi{300}\bg{white}MSAVI=2*NIR&plus;1-\sqrt{\frac{(2*NIR&plus;1)^{2}-8*(NIR-Red)}{2}}) |[EOS Data Analytics](https://eos.com/industries/agriculture/msavi/) |
| Bare Soil | Bare soil index  (BSI) | The BSI shows all vegetation in green and barren ground in red colors. Water appears black. This index helps to discriminate the status of crops (growing, not yet growing), detect recent deforestation and monitor droughts. It can also be used to detect landslides or determine the extent of erosion in non-vegetated areas. ![Equation](https://latex.codecogs.com/png.image?\inline&space;\huge&space;\dpi{300}\bg{white}BSI=\frac{(Red&plus;SWIR1)-(NIR&plus;Blue)}{(Red&plus;SWIR1)&plus;(NIR&plus;Blue)}) | [Sentinel-Hub by Sinergise](https://custom-scripts.sentinel-hub.com/custom-scripts/sentinel-2/barren_soil/) | 


![Screenshot 2022-08-29 174811](https://user-images.githubusercontent.com/50298512/187245770-63638714-7f5f-477f-8301-c79c92160be0.png)
***
**This work was funded by the [German Federal Ministry of Education and Research](https://www.bmbf.de/bmbf/en/home/home_node.html) (BMBF), the framework programme [SPACES II](https://www.fona.de/en/measures/international-cooperation/spaces_ii.php) (Science Partnerships for the Assessment of Complex Earth SystemProcesses in Southern Africa) and the [EMSAfrica project](https://www.emsafrica.org) (grant number 01LL1801E).**
***

