Server requirements:
 - Linux based OS
 - Python 2.7.x
 - MySQL 5.6 and up
 - Redis 2.8.9 and up (lower not tested). Running at the standard port 6379. (package redis-server)
 - Python libraries: virtualenv and pip
 - Geodjango libraries: binutils libproj-dev gdal-bin libgeos-3.4.2 libgeos-dev
 - Libxml libraries: libxml2-dev  libxslt1-dev python2.7-dev


At Zimmerman & Zimmerman we install OIPA on a bare install of Ubuntu 14.04 . To install the requirements on Ubuntu 14.04, run these commands:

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