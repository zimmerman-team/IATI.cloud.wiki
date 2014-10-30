At Zimmerman & Zimmerman we installed OIPA on a bare install of OS Debian 7. The steps taken to get this server ready to install OIPA on it are given below.

Install OS Debian 7

Create user

    adduser oipa
    #prompt for password
    chown users:oipa /home/oipa

Install sudo

    apt-get install sudo

Build essentials

    apt-get install build-essential

Build and install MySQL 5.6 (mysql log file is in /data/mysql, fix I had to do: http://askubuntu.com/questions/102875/mysql-5-5-starts-and-then-instantly-stops )

 - http://weblog.riywo.com/post/35522896526

`sudo apt-get install libmysqlclient-dev`

build & install php 5.5 (Not essential for OIPA, used for phpmyadmin)

    http://www.brandonsavage.net/compiling-php-5-5-from-scratch/

Dont install packages with "apt-get build-dep php5" Instead install all packages listed by that command except the mysql ones.

 - addType in apache conf to recognize php files
 - create symlink -> ln -s /var/run/mysqld/mysqld.sock /tmp/mysql.sock

build & install wsgi
- http://www.rackspace.com/knowledge_center/article/ubuntu-hardy-modwsgi-installation starting at "mod_wsgi Installation: Building and installing mod_wsgi from source"

build & install geos
 - as described here: https://docs.djangoproject.com/en/dev/ref/contrib/gis/install/geolibs/ -> use packages, not source, else use source version used in docs

build & install Redis

    apt-get install tcl8.5
    wget http://download.redis.io/releases/redis-2.8.12.tar.gz
    tar xzf redis-2.8.12.tar.gz
    cd redis-2.8.12
    make
    make test
    make install
    cd utils
    .install_server.sh

start redis:

    service redis_6379 start

