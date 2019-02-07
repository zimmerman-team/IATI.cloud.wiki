Returns a list of IATI Activities available

### Request parameters

* **activity_id** (optional): Comma separated list of activity id's.
* **activity_scope** (optional): Comma separated list of iso2 country codes.
* **recipient_country** (optional): Comma separated list of iso2 country codes.
* **recipient_region** (optional): Comma separated list of region codes.
* **sector** (optional): Comma separated list of 5-digit sector codes.
* **sector_category** (optional): Comma separated list of 3-digit sector codes.
* **reporting_organisation_identifier** (optional): Comma separated list of reporting organisation IATI identifiers.
* **participating_organisation** (optional): Comma separated list of organisation id's.
* **total_budget_value_lte** (optional): Less then or equal total budget value
* **total_budget_value_gte** (optional): Greater then or equal total budget value
* **total_child_budget_value_lte** (optional): Less then or equal total child budget value
* **total_child_budget_value_gte** (optional): Greater then or equal total child budget value
* **planned_start_date_lte** (optional): Date in YYYY-MM-DD format, returns activities earlier or equal to the given activity date.
* **planned_start_date_gte** (optional): Date in YYYY-MM-DD format, returns activities later or equal to the given activity date.
* **actual_start_date_lte** (optional): Date in YYYY-MM-DD format, returns activities earlier or equal to the given activity date.
* **actual_start_date_gte** (optional): Date in YYYY-MM-DD format, returns activities later or equal to the given activity date.
* **planned_end_date_lte** (optional): Date in YYYY-MM-DD format, returns activities earlier or equal to the given activity date.
* **planned_end_date_gte** (optional): Date in YYYY-MM-DD format, returns activities later or equal to the given activity date.
* **actual_end_date_lte** (optional): Date in YYYY-MM-DD format, returns activities earlier or equal to the given activity date.
* **actual_end_date_gte** (optional): Date in YYYY-MM-DD format, returns activities later or equal to the given activity date.
* **activity_status** (optional): Comma separated list of activity statuses.
* **hierarchy** (optional): Comma separated list of activity hierarchies.
* **related_activity_id** (optional): Comma separated list of activity ids. Returns a list of all activities mentioning these activity id's.
* **related_activity_type** (optional): Comma separated list of RelatedActivityType codes.
* **related_activity_recipient_country** (optional): Comma separated list of iso2 country codes.
* **related_activity_recipient_region** (optional): Comma separated list of region codes.
* **related_activity_sector** (optional): Comma separated list of 5-digit sector codes.
* **related_activity_sector_category** (optional): Comma separated list of 3-digit sector codes.
* **transaction_provider_activity** (optional): Comma separated list of activity id's.
* **transaction_date_year** (optional): Comma separated list of years in which the activity should have transactions.

### Aggregations
At the moment it does not allow for direct aggregations on this endpoint.

The /activities/aggregations endpoint can be used for activity based aggregations.

### Result details

Each item contains summarised information on the activity shown, including the URI to the activity detail(s), which contain all the activity information. To show more information in list view the fields parameter can be used. 

For example; fields=activity_id,title,country,any_field.