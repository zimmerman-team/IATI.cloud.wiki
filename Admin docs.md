Admin docs are on the top of our to do list, this section will be extended within the upcoming months.

**First time install**
 1. Go to the Django admin area (siteurl/admin/)
 2. Click on the left menu on IATI management -> Codelists
 3. Hit the update codelists button

Now all codelists will be loaded.

**Update all additional geodata**
 1. Go to the Django admin area (siteurl/admin/)
 2. In the menu on the left, go to all pages under "Geo data" and hit all update buttons.

**Add an IATI XML file**
 1. Go to IATI management -> IATI XML sources
 2. On the right, hit the button "Add iati xml source"
 3. Create a new publisher when necessary, fill in the form and hit the save button

The system will now immediately parse the file, so this may take some time (depending on the xml file size).

**Synchronize XML sources with the IATI registry**

To import all sources, go to:
 1. Task queue
 2. On the right dropdown select "Add new sources from IATI registry"
 3. The parser will now start importing new sources, they will not be parsed immediately. To parse them, add the new task "Update all existing IATI sources". note: When you just need some test data, clear the parser queue via Task queue -> parse queue -> clear queue button after a couple resources are parsed.

**Update indicators**
 1. Go to the Django admin area (siteurl/admin/)
 2. Click on indicator menu button
 3. Click on button Update indicator meta
 4. Click on button Update indicator country data
 5. Click on button Update indicator city data
 6. Click on button Update WB indicator development indicators

All indicator data is now up to date.


