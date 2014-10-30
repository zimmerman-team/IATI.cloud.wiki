To get the data from the DGIS, Netherlands foreign affairs:

    wget http://static.rijksoverheid.nl/bz/iati-activities.xml /var/www/django-oipa-v1/OIPA/iati-activities.xml

Login to virtualenv:

    source /home/oipa-v2/django-oipa-v1/bin/activate

    Go to location of django oipa v1:

    cd /var/www/django-oipa-v1/OIPA/iati

To update the activities:

    ./manage.py import_iati_xml ../iati-activities.xml 

