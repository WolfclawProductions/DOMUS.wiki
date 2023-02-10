This is intended to be a living document as I refine this process

I was asked to find a workflow for bringing published archaeological data into _TwinMotion_, an architectural visualization program published by Epic Games. Using Data found at [The Pompeii Mapping Project](https://digitalhumanities.umass.edu/pbmp/?page_id=273). 

## Basemap and GIS Data

<img width="1513" alt="ArcGIS_Pompeii" src="https://user-images.githubusercontent.com/72935654/218148026-a3f93c3f-49b7-4eb7-b65a-b622900fe7dd.PNG">

I pulled a number of layers from the Pompeii Mapping Project and created a map that includes the Architectures, Buildings, Topography, and Streets, as well as a basic satellite basemap (**Monte_Mario_Italy_2** projection for those trying to replicate). 

# Blender GIS for Archaeological Visualization
Blender GIS can be found [here](https://github.com/domlysz/BlenderGIS).  


## ArcMAP Export

<img width="1538" alt="BlenderGIS_1" src="https://user-images.githubusercontent.com/72935654/218148471-2ed004be-04dc-40ba-977d-d58384000865.png">

In ArcMap I collated the layers I wanted to use. Each layer was saved as a **Shapefile (.shp)** within the Catalog. Further instructions on ArcMap exporting [here](https://pro.arcgis.com/en/pro-app/latest/help/data/geodatabases/overview/export-data.htm)


## Blender GIS Import
First, find a basemap. GIS - Web Geodata - Basemap

<img width="793" alt="BlenderGIS_2" src="https://user-images.githubusercontent.com/72935654/218148628-aa09f895-6c38-4635-9b18-9383ef79e5a2.png">

Basemaps come from a number of sources and can be customized based on needs and map projections. For full documentation on how to manipulate the map, see [here](https://github.com/domlysz/BlenderGIS/wiki/Quick-start). Press G to look up a desired location. This may take a few moments to load. Press E when you are happy with the map. 

<img width="1272" alt="BlenderGIS_3" src="https://user-images.githubusercontent.com/72935654/218149034-b21c6bd0-db9e-4946-9453-f2a17b0ead22.png">

GIS - Web Geodata - SRTM to get elevation and topography. This may take a while. You can also try Get OSM for simple buildings, although this didn't work for my data. 

<img width="564" alt="BlenderGIS_4" src="https://user-images.githubusercontent.com/72935654/218149140-51da09df-687b-40a7-ba76-236ff3f00757.png">

With the Basemap in place we can import shape files. Make sure these are using the same projection as the original ArcMap data. With the Layers in place we can now align them to the basemap. This might take some resizing and rotating to get properly aligned. I've hidden the other layers, only keeping the street layout. Since it will clip through the basemap, we are going to shrinkwrap this layer to the topography. Set the target to the basemap with an offset of around 0.1m. Apply the modifier. 

<img width="1920" alt="BlenderGIS_7" src="https://user-images.githubusercontent.com/72935654/218149486-e6840776-2709-4abb-9728-319258b3bae7.png">

