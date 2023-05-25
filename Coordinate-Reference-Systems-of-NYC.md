We will start with a quick reference cheat sheet and go into background second.

## Quick Reference

| EPSG Code  | Description | ESRI Software Name | lower Left X | Lower Left Y | Upper Right X | Upper Right Y | 
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| [2263](https://epsg.io/2263)  | NAD 83 NY State Plane Projection Lambert Conformal (local shape preserving) Conic  | NAD_1983_StatePlane _New_York_Long_Island_FIPS_3104_Feet | 900000 | 110000 | 1090000 | 295000 |
| [6539](https://epsg.io/6539)  | NAD 2011 NY State Plane Projection | NAD 1983 (2011) StatePlane New York Long Isl FIPS 3104 (US Feet) | 900000 | 110000 | 1090000 | 295000 |
| [4326](https://epsg.io/4326) | WGS84 Geographic Coordinate System, GRS 1980 Reference Ellipsoid Global Datum | GCS_WGS_1984 | -74.3027914 | 40.4681991 | -73.61703247 | 40.97574288 |
| [4269](https://epsg.io/4326) | NAD 83 GRS 1980 Reference Ellipsoid Local Datum | GCS_North_American_1983 | -74.3027914 | 40.4681991 | -73.61703247 | 40.97574288 |
| [3857](https://epsg.io/3857) | Web Mercator: Underlying WGS 84 coordinates projected to a sphere | WGS_1984_Web_Mercator_Auxiliary_Sphere | -8271348.9 | 4934214.8 | -8195010.6 | 5008764.4 |

## Background 

From the [QGIS gentle introduction to GIS](https://docs.qgis.org/3.28/en/docs/gentle_gis_introduction/coordinate_reference_systems.html)

> Map projections try to portray the surface of the earth, or a portion of the earth, on a flat piece of paper or computer screen. In layman’s term, map projections try to transform the earth from its spherical shape (3D) to a planar shape (2D).

> A coordinate reference system (CRS) then defines how the two-dimensional, projected map in your GIS relates to real places on the earth. The decision of which map projection and CRS to use depends on the regional extent of the area you want to work in, on the analysis you want to do, and often on the availability of data."

Here is a nice overview with pictures:
* http://mjfoster83.github.io/projections/index.html#/

Everyone but the 2 authors here needs an occasional refresher on datums and heights.
* https://www.reddit.com/r/gis/comments/9hba0w/what_is_the_difference_between_a_datum_and_a/e6aykdl/
* https://vdatum.noaa.gov/docs/datums.html

Datums and Heights in New York City specifically
* https://web.archive.org/web/20191011125423/https://www.pobonline.com/articles/89732-web-exclusive-the-xs-and-ys-of-the-big-apple
* https://web.archive.org/web/20200303193414/http://www.columbia.edu/cu/lweb/digital/collections/cul/texts/ldpd_7514914_000/ldpd_7514914_000.pdf
