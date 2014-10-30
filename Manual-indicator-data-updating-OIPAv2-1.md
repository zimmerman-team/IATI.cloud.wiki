###From UnHabitat file to CSV
You have to download the following csv template [template_indicator_data_import_v1.csv:](https://www.assembla.com/spaces/oipa/documents/bXLEMaTcir44hcacwqEsg8/download/bXLEMaTcir44hcacwqEsg8)
 - year
 - year_range
 - indicator_id (first check if the indicator data already exists!)
 - friendly_name
 - type_data (i.e. p --> percentage, km, kms --> square, 1000 --> value * 1000)
 - selection_type (i.e. type of fuel, type of street density)
 - deprivation_type (i.e. table 14 --> urban, non slum household, one shelter deprivation)
 - country 
 - city
 - region
 - value
 - description (i.e. the table where the data originated)

An example of a correct data indicator file [table_1_proportion_land_allocated_street_city_core_2013.csv](https://www.assembla.com/spaces/oipa/documents/dD1FsuTcqr44oHacwqjQYw/download/dD1FsuTcqr44oHacwqjQYw)

Copy all data from the main UnHabitat file into the correct columns fields

###How to upload CSV data
Some CSV files are already created. See this folder on github: [CSV files](https://github.com/openaid-IATI/OIPA-V2.1/tree/master/OIPA/indicator/indicator_data_unhabitat_numbers)

Go to the admin site and add this to the link **/admin/indicator/indicatordata/multiupload/**

Click on + Choose indicator file

Click on Start upload.

Indicator data will be saved into the database.

###Deployment
If the server contains the file deploy_oipa.sh in the folder /home/siem than you could run it, and pass the next instruction.

Pull a new version from the Git version control. Install the requirements file with pip install -r requirements.txt. Run python manage.py syncdb.

Now update the table in MySql: IndicatorData, and add a selection_type with varchar 255, it could be a null value.

Now give the folder: OIPA/media/csv_files the following rights: chown -R www-data:www-data media/*. 

###Todo
 - Fix errors of not being able to parse certain countries/cities (need discussion with Siem/Vincent) and suggesting improvements
