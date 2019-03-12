The Department of Information Technology and Telecommunications Geographic Information Systems group maintains Building footprints. See this repository for detailed and, as of 2019, regularly updated metadata.  

https://github.com/CityOfNewYork/nyc-geo-metadata/blob/master/Metadata/Metadata_BuildingFootprints.md

The Department of Information Technology and Telecommunications also maintains a dataset of historic building footprints where demolished buildings are interred.  

### Open Data Portal: Building Footprints

https://data.cityofnewyork.us/Housing-Development/Building-Footprints/nqwf-w8eh

The GIS group in the Department of Information Technology and Telecommunications publishes a slightly processed version of their internal buildings data to the Open Data Portal monthly.

This dataset includes small placeholder triangular building footprints that are marked, appropriately enough, with the feature code "placeholder" (feat_code=1003)  Most users will want to filter these triangles out of the building footprints before use.   

### Open Data Portal: Building Footprints Historical

This may not be regularly updated.  

https://data.cityofnewyork.us/Housing-Development/Building-Footprints-Historical-Shape/s5zg-yzea

### Microsoft's Robot-Generated Building Footprints

Microsoft released an ODBL-licensed nationwide building footprint dataset.  

https://github.com/Microsoft/USBuildingFootprints/

The format is GeoJSON and downloads are chunked by state.  To clip New York City and output a shapefile, ogr2ogr is always a solid option.

   `ogr2ogr -f "ESRI Shapefile" nyc.shp NewYork.json -clipsrc -74.3027914 40.4681991 -73.61703247 40.97574288`




