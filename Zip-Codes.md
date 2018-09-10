General refresher on United States Postal Service (USPS) zip codes, which aren't real geographies, and Zip Code Tabulation Areas (ZCTAs, pronounced "zic-tuhs"), which are approximations of zip codes.

https://github.com/iandees/wtf-zipcodes

The USPS site for pricing direct mailers may be useful for visualizing mail carrier routes and PO boxes relative to USPS zip codes 

https://eddm.usps.com/eddm/customer/routeSearch.action

### Open Data Portal

https://data.cityofnewyork.us/Business/Zip-Code-Boundaries/i8iw-xf4u

The polygons in this dataset overlap, with smaller zip codes fully contained within larger zip codes (ex 10151 contained by 10022).  Most mapping software orders shape rendering by the order of records in the data, usually a synthetic key.  So a naive mapping of these zip codes will often cause 10151 to disappear "behind" 10022.

There's no clear metadata on the source of this Open Data Portal file other than a source of "Department of Information Technology and Telecommunications" (DoITT).  The name of the downloaded shape file is "ZIP_CODE_040114" and the metadata also appears to indicate that the data was created circa 2014 A.D.  When the Open Data Portal team reached out to folks at the Department of City Planning and the Department of Information Technology and Telecommunications no one in either of the relevant groups claimed responsibility for this dataset.

The data is different enough from Census Zip Code Tabulation Areas that it may have been purchased from a vendor (this is common for zip code data) and has been kicking around city agencies as the official zip codes for years.

As of Summer 2018 the dataset contains 263 "zip codes," which matches the 263 zip codes in the Department of Information Technology and Telecommunications' zip code layer in the internal Citywide Street Centerline database.  So this dataset may be actively updated and pushed to the open data portal, or it may be that the same 4 year old dataset is just hanging around, becoming finely aged.  


### Other Sources

US Census Bureau Tiger Line Shape Files (ZCTAs)

https://www.census.gov/cgi-bin/geo/shapefiles/index.php

US Census Bureau ZCTA Cartographic Boundary Files (generalized).  

https://www.census.gov/geo/maps-data/data/cbf/cbf_zcta.html







