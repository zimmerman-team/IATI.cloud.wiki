API request may include q parameter. This parameter controls text search and contains expected value.

By default, searching is performed on:

* **iati_identifier** the IATI identifier
* **title** narratives
* **description** narratives
* **recipient_country** recipient country code and name
* **recipient_region** recipient region code and name
* **reporting_org** ref and narratives
* **sector** sector code and name
* **document_link** url, category and title narratives
* **participating_org** ref and narratives

To search on subset of these fields make use of the **q_fields** parameter, for example:
 
q_fields=iati_identifier,title,description

By default, search only return results if the result resembles a full word. This can be altered through the q_lookup parameter. Options for this parameter are:

* **exact** (default): Only return results when the query hit is a full word.
* **startswith**: Also returns results when the word stars with the query.