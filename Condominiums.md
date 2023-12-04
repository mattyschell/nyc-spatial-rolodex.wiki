The New York City Department of Finance tracks condominiums in the [Property Information Portal](https://propertyinformationportal.nyc.gov/). The Condo data contains one or more records for each condominium complex in New York City. The unique key for this table is Condo_Key concatenated with Condo_Base_BBL (boro, block,lot). 

In those instances where a condominium exists on multiple base lots, multiple records will exist in this table. Each record can only have a single billing lot. 

### NYCMaps ArcGIS Online

The Department of Finance publishes the most current condominium dataset from this service.
 
https://services6.arcgis.com/yG5s3afENB5iO9fj/ArcGIS/rest/services/v_PIP_SCAR_Tables_view/FeatureServer/1

### NYC Open Data

You may also find condos on NYC Open Data but they are buried inside of a zip file of an export of the full database.  

https://data.cityofnewyork.us/Housing-Development/Department-of-Finance-Digital-Tax-Map/smk3-tmxj