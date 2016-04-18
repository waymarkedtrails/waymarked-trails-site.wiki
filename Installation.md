Waymarked Trails (WT) is a web application built on mostly standard UNIX
server applications (Linux, Apache, PostgreSQL, Python, Django). This guide should be pretty thorough, and is based on an installation on [Debian](http://www.debian.org/) Jessie.

You should update your system package repository
information before starting installation with `sudo apt-get update`.

This guide is made for setting up one theme (hiking), you'll have to repeat some steps to set up for several themes.

## Hardware requirements

Waymarked Trails is made to work with very high amounts of data, depending on how big an area you want to cover. The site currently is run on a server with 64 RAM and needs around 160 GB hard disk space. However, if you have time to wait for a database import, and do not need to create your own tiles a small server slice or older computer will do.

## Install required software

    sudo apt-get install git

Waymarked Trails needs to be downloaded with git.
You only need to install ‘git’, no other packages are needed. You might
also want to go on and make a fork of [Waymarked
Trails](https://github.com/lonvia/waymarked-trails-site) where you work on
your changes. In that case, the [Github guide](http://help.github.com/linux-set-up-git/#_set_up_ssh_keys)
is good for setting up git. Do the “Set up SSH keys” and “Set up your info”
parts and the part on how to make a fork.

### Python with SQLAlchemy and cherrypy

#### Python

Waymarkedtrails is mostly written in Python. Note that Python 3 is required,
older versions will not work. You need to install the Python base packages
from Debian and in addition some modules in their latest version using
the 'pip' tool.

Install required python tools:

    sudo apt-get install python3 python3-psycopg2 python3-shapely python3-pip python3-cairo python3-gi python3-gi-cairo python3-gdal python3-scipy python3-yaml

(python-yaml is used for the help pages, python-shapely, python-numpy and python-cairo are required by osgende which we install further on).

#### SQLAlchemy and cherrypy

SQLAlchemy is an SQL toolkit. Waymarkedtrails uses the core implementation extensively
to create and format SQL queries and access the database.

Cherrypy is a slim WSGI websever framework that serves the API. In addition, Jinja2 is
used to format the HTML pages and [webassets](https://github.com/miracle2k/webassets)
allows to compress JavaScript and CSS into a more compact format. Finally, Babel
is responsible for translation of the website.

Install add-ons:

    sudo pip3 install SQLAlchemy==1.0.8 GeoAlchemy2==0.2.5 SQLAlchemy-Utils CherryPy==3.8.0 Babel==2.2.0 Jinja2==2.8 Markdown==2.5.1 webassets==0.11.1 cssutils==1.0.1
    
### osgende

osgende is a collection of Python scripts used to process OSM data both when importing the data to postgresql and when cherrypy presents the data. You will need to install the scripts globally.

Install latest version of osgende:

    git clone --depth=1 https://github.com/lonvia/osgende.git
    cd osgende
    sudo pip install osgende/

### PostgreSQL and add-ons

PostgreSQL is the database used to serve information about the routes and render
overlay tiles. The database is fed by data from OpenStreetMap which is processed
with osgende. [Make sure your environment is UTF-8](http://siddhi.blogspot.no/2011/08/setting-up-postgres-on-ubuntu-1004.html).

Install PostgreSQL:

    sudo apt-get install postgresql postgresql-9.4-postgis postgresql-contrib

(Most of the extra packages are needed to make PostgreSQL "geoaware".)

## Install Waymarked Trails

Now we have prepared all the dependencies for WT and can download the code for Waymarked Trails itself.
For testing and debugging you can clone the git repository into an arbitrary directory and test with the cherrypy development web server. For a production machine you'd probably want to use an Apache server. Here, we first test with the cherrypy server, and then set up Apache. In this guide we install to the home directory for testing, thus our WT install path will be `~/waymarked-trails-site`.

Download Waymarked Trails:

    git clone https://github.com/lonvia/waymarked-trails-site.git
    
Django-assets that we installed earlier requires its own cache directory. You can easily make it yourself and give apache ownership with:

    cd ~/waymarked-trails-site/frontend/static
    mkdir .webassets-cache
    chown www-data:www-data .webassets-cache

### Set up the database

We are calling the database "planet", but you can name your database as you want, for example based on coverage area.

You will need two different users for PostgreSQL. The first needs superuser rights and is responsible for creating and updating the database. Normally, this should be your user login. The second user is used by apache/cherrypy to access the database in read-only mode.

Create both users for PostgreSQL:

    sudo su postgres
    createuser www-data
    createuser -s [you]
    exit

(FIXME: Should probably use `createuser -S` for www-data, or even be more specific to avoid interactive role questions.)

You can set up a password for the osm user, to make your DB more secure. Here we set it up in a way that all users can access the DB as this user, which is okay because it has very limited rights anyway and our database is not accessible from the outside. 

Get the planet.osm.pbf or an extract for your area from [one of the mirrors](http://wiki.openstreetmap.org/wiki/Planet.osm):

    wget [URL]

Import planet/excerpt and set up a few additional indices and rights:

    cd ~/waymarked-trails-site
    ./makedb.py -j 4 -f [your_download.pbf] db import
    ./makedb.py db prepare

Next you will need a country table. You should use the precomputed country tables from
the Nominatim project like this:

    cd  /tmp
    git clone -n https://github.com/twain47/Nominatim --depth 1
    cd Nominatim
    git checkout HEAD data/country_osm_grid.sql

    psql -d planet -c "DROP table IF EXISTS country_osm_grid"
    psql -d planet -f data/country_osm_grid.sql
    psql -d planet -c "ALTER TABLE country_osm_grid ADD COLUMN geom geometry(Geometry,3857)"
    psql -d planet -c "UPDATE country_osm_grid SET geom=ST_Transform(geometry, 3857)"
    psql -d planet -c "ALTER TABLE country_osm_grid DROP COLUMN geometry"

Create the derived tables:

    cd ~/waymarked-trails-site
    ./makedb.py hiking create
    ./makedb.py -j 4 hiking import

The "-j" option on the last command specifies number of threads, which you should adjust to the number of processor cores available to you. You may list your number of cores with `grep processor /proc/cpuinfo | wc -l`

### Edit settings

You should look through and edit `config/siteconfig.py` and
the settings files for those route categories that you are going to use in `django/src/routemap/sites/settings`.
You can define your own local common settings in 
`config/siteconfig_local.py` to prevent conflicts when upgrading WT.
Although the [secret key](https://docs.djangoproject.com/en/1.4/ref/settings
/#secret-key) is only needed when the admin interface is enabled, django
will complain, and you might need it in the future. You may generate a random
40 character string like so:

    < /dev/urandom tr -dc [:alnum:] | head -c40 | more

### Make update stamp

Normally the correct update date is written by the script that updates the database, which isn't part of the software package, so to begin you can manually make a date stamp (use the date of the database dump you downloaded):

    echo 2011-11-11T11:11:11Z > last_update

## Test your setup

If everything is set up correctly you should now be able to test your setup
with the Django built in web server on port 8000:

    cd django/src/routemap
    python manage.py runserver hiking

The built in webserver will take into account changes you do to the code
immediately, and you should be able to run it as a regular user.

## Set up for production

A production environment requires some more software and setup such as a proper web server, a mechanism to push changes, and a mechanism for updating the route database.

### Prepare website directory

We'll set up your installation so that you can push changes to it using git (see [stackoverflow.com] (http://stackoverflow.com/questions/3838727/git-post-receive-hook-for-website-staging) and [toroid.org](http://toroid.org/ams/git-website-howto) for reference):

Make your bare repository to push to:

    git clone --bare waymarked-trails-site

Prepare installation directory:

    sudo mkdir -m 2775 -p /srv/www/wt-test

Own the new directory:

    sudo chown -R [youruser].[yourgroup] /srv/www/wt-test

Add a post-receive hook so that the website is updated after we push:

    cat > waymarked-trails-site.git/hooks/post-receive
    #!/bin/sh
    GIT_WORK_TREE=/srv/www/waymarked-trails-site git checkout -f
    cd /srv/www/wt-test/django
    django-admin compilemessages
    sudo service apache2 reload
    
    chmod +x waymarked-trails-site.git/hooks/post-receive
    
The git repository of WT does not contain the compiled locales necessary for internationalisation to work (see [[Translation]]), and therefore they are compiled in the post-receive hook.

You can now set up your bare repository (in your home directory) as remote, and each time you push to it, it will update the website directory and reload the web server. You can keep the non-bare repository and push from it, or simply delete it and push from your local computer (assuming you have waymarked-trails-site on a server with ssh).

### Apache web server

See [Apache 2 webserver on Debian 6](http://library.linode.com/web-
servers/apache/installation/debian-6-squeeze) for basic Apache setup.

WT provides apache configuration files, but can be used with other web servers
supported by Django (for example Nginx). Apache with python and
[mod_wsgi](https://docs.djangoproject.com/en/1.4/topics/install/#install-
apache-and-mod-wsgi) support is used in this guide.

Install Apache and support packages:

    sudo apt-get install apache2 libapache2-mod-python libapache2-mod-wsgi

#### Set up apache

You need to configure Apache for your site, the more common way is to set up a
Virtual Environment:

    sudo nano /etc/apache2/sites-available/wt-test
    
Insert:

````
    <VirtualHost *:80>
        ServerAdmin [your@e-mail.com]
        ServerName [yourdomain.com]

    WSGIDaemonProcess hiking
    WSGIProcessGroup hiking
    WSGIScriptAlias / /srv/www/wt-test/django/src/routemap/sites/wsgi.py

    </VirtualHost>
````

To serve your own tiles you also need to add rewrite rules (the directories of higher zoomlevels are split to avoid having too many files per subdirectory) and alias for the tiles (since they are outside django directories) to the virtual environment.

The default WT configuration assumes that each route category (hiking,
cycling, etc.) has their own sub-domain (hiking.waymarkedtrails.org, cycling.waymarkedtrails.org,
etc.), and thus you’d need to set up a virtual environment for each category.

Disable default config:

    a2dissite default

Enable your virtual environment config:

    a2ensite wt-test

Enable the rewrite module:

    a2enmod rewrite

Your regular Apache setup should also be working by now:

    service apache2 restart

### Turn off debugging and serve static media

For production, you'd want to turn off debugging both to speed things up and not expose your users to too many technical details. Before you turn it off though, you have to set up serving of your static files, which will not be handled by django after debugging is turned off.

The simplest way to serve static media is to set it up on a dedicated (sub)domain. Assuming you have a domain static.domain.com, set up a virtual environment in apache as follows:

    <VirtualHost *:80>
        ServerAdmin [your@e-mail.com]
        ServerName [static.yourdomain.com]

        DocumentRoot /srv/www/wt-test/static
        <Directory /srv/www/wt-test/static>
            Options +SymLinksIfOwnerMatch -MultiViews
            AllowOverride None
            ExpiresActive On
            ExpiresDefault "access plus 1 year"
            Order allow,deny
            allow from all
       </Directory>

       Alias /admin/ /usr/share/pyshared/django/contrib/admin/media/
    </VirtualHost>

The Expire directives make sure that the browser caches the media as long as possible. You need to enable apache's expires module for that to work:

    a2enmod expires

Finally, you need to point your installation to the right URL. Add the following directive to `config/siteconfig_local.py`:

    MEDIA_URL = 'http://static.yourdomain.com'

Now you can also turn off debugging, by adding the following directive:

    DEBUG = False

And finally you activate it all with:

    service apache2 restart

### Render your own tiles

With the setup until now, you have used tiles from the Waymarked Trails project.

#### Install mapnik

WT requires a version of Mapnik customised by @lonvia (see diff at below URL). As such we need to download the customised source, install dependencies, build and install Mapnik.

Download with git:

    git clone https://github.com/lonvia/mapnik.git

Install dependencies:

    apt-get install libfreetype6-dev libxml2-dev libltdl-dev libpng-dev libtiff-dev libproj-dev libicu-dev libboost-dev libboost-system-dev libboost-filesystem-dev libboost-regex-dev libboost-thread-dev libboost-python-dev libboost-program-options-dev libsqlite3-dev

Configure, make and install [as described in the Mapnik docs](https://github.com/mapnik/mapnik/blob/master/INSTALL.md):
    ./configure && make && make install

Note that if you are to render tiles with Chinese or Korean characters you also need to install `fonts-arphic-bkai00mp fonts-arphic-bsmi00lp fonts-arphic-gbsn00lp fonts-arphic-gkai00mp fonts-baekmuk`

#### Render the tiles

Prepare the tile directory:

    mkdir -m 2775 -p /srv/www/tiles/hiking
    chown -R vagrant.vagrant /srv/www/tiles

If you have you have used a name other than "planet" on your database, you need to specify it in `db/styles/inc/datasource.inc`.

Render:

    osgende-mapgen -j 4 -r -d planet -u osm -z 0-17 -c hiking.defstyle /srv/www/wt-test/db/styles/hikingmap.xml /srv/www/tiles/hiking/

### Updates

(FIXME: Draft. Make your own script.)

Set up osmosis for diffs:

    mkdir osmdiffs
    osmosis --rrii workingDirectory=osmdiffs

Change the base url to desired interval (minutely, hourly or daily) and/or region:

    nano osmdiffs/configuration.txt

Make state file (state.txt) for your initial database at [toolserver.org](http://toolserver.org/~mazder/replicate-sequences/) and add it to the osmdiffs directory.

Make diff file from last state:

    osmosis --rri osmdiffs --simc --wxc diffile.osc

Do the update:

    echo "truncate node_changeset; truncate way_changeset; truncate relation_changeset;" | psql -d planet
    osgende-import -d planet -m 10000000 -t /tmp diffile.osc
    cd waymarked-trails-site/db/src
    python makedb.py -j 4 -d planet hiking update
    osgende-mapgen -j 4 -r -d planet -z 0-17 -q hiking.defstyle -c hiking.changed_objects /srv/www/wt-test/db/styles/hikingmap.xml /var/www/tiles/hiking/

Add timestamp to last_update:

    grep timestamp osmdiffs/state.txt | sed 's:timestamp=::;s:\\::g' > /srv/www/wt-test/waymarked-trails-site/last_update
    
## Elevation profile

To make elevation profiles, you need a digital elevation model (DEM), see [[elevation profile preparation]] for more information.

Requirements:

    apt-get install python-gdal python-scipy python-pyproj
    pip install geojson