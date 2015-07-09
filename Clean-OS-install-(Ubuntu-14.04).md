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


Follow the instructions on installing OIPA given here.