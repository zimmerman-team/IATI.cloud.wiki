# Docstore workplan (technical)
>##SPRINT 3 (Ongoing): 

>#Step 1 "Document type filter" - 2 days
- Add document type filter + unittest  - 8 Houres.
- Combine document filter with serach results + unittest  - 8 Houres

>#Step 2 "Add odt and xlsx" - 1.5 days
- Add xlsx file type (Full text library doesn(t support xlsx type) - 8 Houres.
- Add odt file type to collection task - 4 Houres

>#Step 3 "HTML page content parsing" - 1.5 days
- Parse HTML page text content - 8 Houres
- Add html type to collection task- 4 Houres.

>#Step 4 "Deployment, Tests and validation" - 1 days
- Tests and validation - 8 Houres.

Previous Steps:
>##SPRINT 2 (Closed): 
>#Step 1 "DocStore Build and Error Management" - 2 days
- Docstore Build and errors monitoring - 8 Houres.
- Docstore Document Models creation and population - 8 Houres

Status update: Finished on 09 Dec.

>#Step 2 "Docstore New End Point and indexing" - 2 days
- New End point creation (views and Serializers) - 8 Houres
- Documents indexes creation - 8 Houres.

Status update: Finished on 13 Dec.

>#Step 3 "Deployment, Tests and validation" - 1 days
- Tests and validation - 8 Houres.

Status update: Finished on 16 Dec. Additional tasks: Add unittest, xls and doc/docx file types
  
>##SPRINT 1 (Closed):
># Step 1 "DocStore Creation" - 2 days:
- IATI Source Analysis and Sample file identification (4 Hours).
- Download a document to DocStore using a test script (8 Hours).
- Integration to OIPA code base to build the docstore (4 Hours).

Status update: Finished.

The IATI data parsing process take more than 12 Hours to get the whole data from IATI Sources. This will evaluated after DocStore integration. If needed, some extra parsing troubleshooting will be required if some parsing errors will appear.

># Step 2 "Document Indexing Development" - 2 days:
- Serach Engine installation and tests (6 Hours).
- Document Search Index integration to OIPA (6 Hours).
- Search Result display in web page (4 Houres).

Status update: Finished. Integration with exiting Endoint is done. The new endpoint will be added at the end.

By the end of this step the DocStore will be ready for validation in order to move forward to next step.

># Step 3 "Document Search Filter" - 2 days:
- Implement DocStore Categorization by doc Type (6 Houres).
- Implement serach by Document title and doc type (6 Houres).
- Tests and validation (4 Houres).

Status update: moved to next sprint.

First basic filter will be proposed. Enhanced features can be added if required.

># Step 4 Integration to OIPA Codebase and corrections- 2 days:
- OIPA integration to DocStore verifications. The searched Docs should refer to IATI element oroginated from (6 Houres).
- OIPA integration acceptance, discussion and enhancements proposals (10 Houres).

Status update: Finished. Scope clarification is done.``
