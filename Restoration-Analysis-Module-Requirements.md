**Data Requirements for Analysis**

Rasters should be provided as TIFFs to the GIS Analyst in the following format:
* 8 bit unsigned integer
* No pyramids built
* Statistics calculated
* Values in the rasters incrementing by 1 (e.g. 0,1,2,3,4,5,6)
* NoData value set to 255
* In the local projection of the country

There should be Rasters for the following indicators with these values:

_Land Cover_
* 0 = No Data
* 1 = Forestland
* 2 = Grassland
* 3 = Cropland
* 4 = Wetland
* 5 = Settlement
* 6 = Otherland

_Population Density_
* 1 = <=20
* 2 = 20-50
* 3 = 50-150 
* 4 =  150-500
* 5 = >500

_Slope_ 
* 1 = <=30%
* 2 = 30-60%
* 3 = >60%

_Tree Cover Density_
* 1 = <=10%
* 2 = 10-30%
* 3 = >30%

_All Options TIFF for slope analysis_
* 1 = Area not meeting criteria for any potential/no data
* 2 and up => potential restoration options


The first 5 TIFFs should always be added to the Mosaic Dataset in this order:
* Land Cover
* Population Density
* Slope 
* Tree Cover Density
* All Options TIFF for slope analysis

![](http://blueraster-wri.s3.amazonaws.com/imgs/image_service.png)

This is to minimize the configuration for the users when creating the application in ArcGIS Online and because these 5 rasters are required for the analysis.  The other rasters (OBJECTIF 6+) are the different restoration options and can change per country.

**Data Requirements for MapService/WebMap**
* Include all layers that users can analyze so that they can verify the numbers they see in the analysis visually on the map.
* Build Pyramids for faster display
* All layers should be in Web Mercator Auxiliary Sphere projection

**Configuring the application in ArcGIS Online**
* Check the checkbox to turn on the analysis module
* Enter the image service url for your country – should be provided by GIS Analyst
* Enter the names of the restoration options (in the order you want them to appear in the analysis dropdown in the application) comma separated by their OBJECTID in the analysis service in the individual lines provided.
* Enter the names of the slope analysis values (minus the first one which should be ‘Area not meeting criteria’) from the All options layer, separated by semicolons, and in the order their values appear in the raster. 

![](http://blueraster-wri.s3.amazonaws.com/imgs/config.png)