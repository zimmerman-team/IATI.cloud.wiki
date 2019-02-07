### Publisher List

Returns a list of IATI Publishers stored in OIPA.

Request parameters

* id (optional): Publisher id to search for.
* publisher_iati_id (optional): Publisher IATI id to search for.
* display_name (optional): Publisher IATI Registry display name to search for.
* name (optional): Publisher IATI Registry name to search for.

### Result details

Each result item contains short information about the publisher including the URI to publisher details.

URI is constructed as follows: /api/publishers/{publisher_iati_id}