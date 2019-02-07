### Result Aggregations

Returns aggregations based on the item grouped by, and the selected aggregation.

### Group by options

API request has to include group_by parameter.

This parameter controls result aggregations and can be one or more (comma separated values) of:

* **result_indicator_title**
* **result_title**

### Aggregation options

API request has to include aggregations parameter.

This parameter controls result aggregations and can be one or more (comma separated values) of:

* target Indicator period target. Currently breaks on non number results.
* actual Indicator period actual. Currently breaks on non number results.

### Request parameters

All filters available on the Activity List, can be used on aggregations.