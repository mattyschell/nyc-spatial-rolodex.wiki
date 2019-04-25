The Department of City Planning releases borough boundaries via the Open Data Portal. 


### Open Data Portal

Water Included:

https://data.cityofnewyork.us/City-Government/Borough-Boundaries-Water-Areas-Included-/tv64-9x69

Clipped to Shoreline

https://data.cityofnewyork.us/City-Government/Borough-Boundaries/tqmj-j8zm

The description for this dataset says "water excluded" but doesn't in fact exclude interior water.  The Department of Information Technology and Telecommunications maintains non-published landmass and borough datasets that exclude interior water.

### Boundary Notes

For both datasets there are a couple of spots where the tiny island of Manhattan has greedily chomped off bits of what any rational large borough resident expects to be part of their borough.  See for example the low-water mark on the Brooklyn and Queens shorelines that defines the borough boundary, meaning that when dunking a basketball on the courts of Brooklyn Bridge Park pier 2 you are dunking on Manhattan.  This factoid is significantly less fun when you are a GIS analyst who can't dunk and who generates sliver polygons when processing datasets that are clipped by borough boundaries.

There's also a chunk of Manhattan on the other side of the Spuyten Duyvill Creek named Marble Hill which deserves its own Wikipedia explanation. https://en.wikipedia.org/wiki/Marble_Hill%2C_Manhattan

You also probably don't want to look too carefully at Liberty Island.

Less controversial is the borough boundary line through Shooter's Island between the north shore of Staten Island and New Jersey.  This is correct but may look strange on a cartographic product that shows only New York City territory.  Some harried cartographers leave the whole island in New York City since no one will notice.

There's a fair amount of inertia to keep these boundaries as they are, not least because when redistricting requires contiguous shapes it can be advantageous to string some of these oddities together.  
 




### Other Sources

US Census Bureau Tiger Line shapefiles (layer type Counties and Equivalents)

https://www.census.gov/cgi-bin/geo/shapefiles/index.php

US Census Bureau Cartographic Boundary Files.  Generalized for 3 target map scales.

https://www.census.gov/geo/maps-data/data/cbf/cbf_counties.html





