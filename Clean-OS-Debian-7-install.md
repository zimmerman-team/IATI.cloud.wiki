At Zimmerman & Zimmerman we install OIPA on a bare install of Ubuntu 14.04 . The steps taken to get this server ready to install OIPA on it are given below.


The following commands are done to install packages.

    #!/bin/bash
    sudo apt-get update

    # git + python packages
    sudo apt-get install -y git
    sudo apt-get install -y python-dev build-essential python-virtualenv
    sudo apt-get install -y libxml2-dev libxslt1-dev

    # mysql-5.6
    sudo apt-get install -y libmysqld-dev
    sudo apt-get install -y mysql-server-5.6

    # GEOS
    sudo apt-get install -y binutils libproj-dev gdal-bin libgeos-3.4.2 libgeos-dev

    # redis
    sudo apt-get install -y redis-server

Next, clone OIPA, set-up a virtualenv and install python libraries


    git clone https://github.com/openaid-IATI/OIPA.git
    sudo -u oipa virtualenv .env
    sudo -u oipa .env/bin/pip install -r /OIPA/requirements.txt
    sudo -u oipa .env/bin/pip install -r /OIPA/test_requirements.txt
    sudo -u oipa echo "source ~/.env/bin/activate" >> .bashrc

Next, create a database in mysql. 

    mysql -u root -p
    # type in the root password you set while installing mysql-server-5.6
    CREATE USER 'oipa' IDENTIFIED BY 'yourpassword';
    CREATE DATABASE IF NOT EXISTS oipa;
    GRANT ALL PRIVILEGES ON oipa.* TO oipa@localhost IDENTIFIED BY 'oipa';
    FLUSH PRIVILEGES;
    EXIT;

Next, create a `local_settings.py` file in the `/OIPA/OIPA/` folder including at least these configurations;

    SECRET_KEY = '__SECRET_KEY__'

    DATABASES = {
        'default': {
            'ENGINE': 'django.contrib.gis.db.backends.mysql',
            'NAME': 'oipa',
            'USER': 'oipa',
            'PASSWORD': 'yourpassword',
            'HOST': '127.0.0.1',
            'OPTIONS': {
                'init_command': 'SET storage_engine=INNODB;',
            }
        },
    }
    
    STATIC_URL = '/static/'
    
    RQ_QUEUES = {
        'default': {
            'HOST': 'localhost',
            'PORT': 6379,
            'DB': 0,
        },
        'parser': {
            'HOST': 'localhost',
            'PORT': 6379,
            'DB': 0,
        }
    }

Next, sync the database, and create a user.

    # Run syncdb
    sudo -u oipa .env/bin/python /OIPA/manage.py syncdb --noinput
    sudo -u oipa .env/bin/python /OIPA/manage.py loaddata /OIPA/etc/superuser.json


Next, set up nginx/apache to your preferences and run OIPA on it. For guidelines on how to do this with nginx/uwsgi see [this page](http://uwsgi-docs.readthedocs.org/en/latest/tutorials/Django_and_nginx.html)






Note; a full install script will be available soon. 