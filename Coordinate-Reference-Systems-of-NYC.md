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

## Timeline



North American Datum Coordinate Reference Systems:

1. NAD 83
2. NAD 83 (HARN)
3. NAD 83 (CORS96)
4. NAD 83 (2007 readjustment) http://www.ngs.noaa.gov/NationalReadjustment/
5. NAD 83 (2011 readjustment) http://www.ngs.noaa.gov/web/surveys/NA2011/
6. NAPGD2022 

Corresponding New York City coordinate reference systems

1. http://epsg.io/2263
2. http://epsg.io/2908
3. ?
4. http://epsg.io/3628
5. http://epsg.io/6539
6. SPCS2022 

A blog post describing this history: https://nycitymap.wordpress.com/2016/09/13/nyc-projected/

The positional shifts in these coordinate reference systems can be up to about 3/4 of a meter. It is always best to state precisely which one a dataset uses.

![coordinatereferencesystem20190521_1](https://github.com/mattyschell/nyc-spatial-rolodex/assets/3792238/75111571-965e-4227-8ee2-808c2bc9b83c)

## Future

### NAPGD2022

A naive summary attempt - the National Geodetic Survey will be "Positioning America For The Future" in 2022 with some new datums and reference systems. The new datum will be based on a new GEOID (GEOID 2022) named the "North American-Pacific Geopotential Datum of 2022" aka NAPGD2022. It will be GPS-based instead of line of sight from benchmark to benchmark. Since it uses GPS instead of benchmarks it can also stretch across water, sewing island territories onto the North American Datum at long last.

The difference in accuracy for most locations will amount to centimeters. This may seem like overkill for some of us, but for those involved in 3D underground or LIDAR projects this gets real real fast.

In order to prepare your legacy data to transform it into the NAPGD2022 of the future, you must know what your existing data is. Be sure to include as much detail as possible in the metadata. However if the accuracy of a dataset is already a meter, for example, it doesn't matter if you have oldskool NAD83 or the NAD83 2011 readjustment or whatever. Just call it NAD83 generically and transform it to NAPGD2022.

### SPCS2022

State Plane Coordinate Systems of 2022 are under development. Hold onto your hats for possible Oblique Mercator Long Island projections.

![coordinatereferencesystem20190521_2](https://github.com/mattyschell/nyc-spatial-rolodex/assets/3792238/8aaa85ee-0427-4dbb-b9e0-6b1ca4c7d83d)

Again, for most of us this is thimbles of proverbial water under the bridge. But if you are a management person involved in RFPs and contracts you will most definitely want to be sure that the language you are looking at is very clear about which coordinate reference system data will be delivered in. And starting around 2022, especially for you 3D people, you're gonna want the data pipeline to transition to deliveries based on the 2022 datum with a local reference system in international feet, no more of that wacky US Survey Foot business allowed.


