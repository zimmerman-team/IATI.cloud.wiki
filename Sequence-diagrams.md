To be made sequence diagrams:


**IATI**
 - Update total budget
 - Update organization names

**IATI synchroniser**
 - Parse single IATI source
 - Parse all sources
 - Parse sources over their update interval
 - Parse sources not parsed in the last x days
 - Update publisher activity count
 - Parse all sources of a publisher
 - Count all publisher activities
 - Synchronise sources with IATI API
 - Synchronise code lists with IATI API

**API**
 - Perform activity-list call
 - Perform activity call
 - Perform activity-filter-options call
 - Perform indicator-country-data call
 - Perform indicator-country-filter-options call
 - Perform country-geojson call
 - Perform adm1-region-geojson call

**Cache**
 - Update caches
 - Update requests
 - Cache all requests

**Currency converter (concept, not implemented yet)**
 - Update all converted values
 - Convert single transaction values
 - Add to to_convert list

**Logging**
 - different logger processes