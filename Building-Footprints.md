The Department of Information Technology and Telecommunications Geographic Information Systems group maintains Building footprints. See this repository for detailed but slightly dated metadata.  

https://github.com/CityOfNewYork/nyc-geo-metadata/blob/master/Metadata/Metadata_BuildingFootprints.md


The Department of Information Technology and Telecommunications also maintains a dataset of historic building footprints, where demolished buildings go to die.  The city does not publish this building footprint cemetery.

### Open Data Portal

https://data.cityofnewyork.us/Housing-Development/Building-Footprints/nqwf-w8eh

The GIS group in the Department of Information Technology and Telecommunications publishes a slightly processed version of their internal buildings data to the Open Data Portal monthly.

This dataset includes small placeholder triangular building footprints that are "marked for construction" where editors do not have available imagery or other city records indicating the building footprint.  Many users will want to filter these triangles out of the building footprints before use.   To identify most of these triangles:

* Number of vertices is 4
* last_status_type is 'Marked for Construction' 
* Area is less than 150 square feet

This will get most, but not all triangles.  Good luck.

### Microsoft's Robot-Generated Building Footprints

Microsoft released an ODBL-licensed nationwide building footprint dataset.  

https://github.com/Microsoft/USBuildingFootprints/

The format is GeoJSON and downloads are chunked by state.  To clip New York City and output a shapefile, ogr2ogr is always a solid option.

   `ogr2ogr -f "ESRI Shapefile" nyc.shp NewYork.json -clipsrc -74.3027914 40.4681991 -73.61703247 40.97574288`




