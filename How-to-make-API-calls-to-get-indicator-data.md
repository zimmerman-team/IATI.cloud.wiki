###Getting data based on cities
Getting a list of possible indicators for cities including cities:
 - http://dev.oipa.openaidsearch.org/api/v3/indicator-city-filter-options/?format=json

Getting data about an indicator:
 - http://dev.oipa.openaidsearch.org/api/v3/indicator-city-data/?format=json&indicators__in=cpi_6_dimensions

You will be able to filter on `countries__in, cities__in, regions__in, years__in, indicators__in`. Add these arguments to the query string.

I.e. filter on year = 2013 and indicator = cpi_6_dimensions: 
 - http://dev.oipa.openaidsearch.org/api/v3/indicator-city-data/?format=json&indicators__in=cpi_6_dimensions&years__in=201

###Getting data based on countries
Getting a list of possible indicators: 
 - http://dev.oipa.openaidsearch.org/api/v3/indicator-country-filter-options/?format=json

Getting data about an indicator:
 - http://dev.oipa.openaidsearch.org/api/v3/indicator-country-data/?format=json&indicators__in=population

You will be able to filter on `countries__in, regions__in, years__in, indicators__in`. Add these arguments to the query string.

I.e. filter on year = 2000 and indicator = population: 
- http://dev.oipa.openaidsearch.org/api/v3/indicator-country-data/?format=json&indicators__in=population&years__in=2000