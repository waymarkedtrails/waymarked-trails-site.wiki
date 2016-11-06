Waymarked Trails (WT) is a web application built on mostly standard UNIX
server applications (Linux, Apache, PostgreSQL, Python, CherryPy). This guide should be pretty thorough, and is based on an installation on [Debian](http://www.debian.org/) Jessie.

You should update your system package repository
information before starting installation with `sudo apt-get update`.

This guide is made for setting up one theme (hiking), you'll have to repeat some steps to set up for several themes.

## Hardware requirements

Waymarked Trails is made to work with very high amounts of data, depending on how big an area you want to cover. The site currently is run on a server with 64 RAM and needs around 160 GB hard disk space. However, if you have time to wait for a database import, and do not need to create your own tiles a small server slice or older computer will do.

## Install required software

### Git
    sudo apt-get install git

Waymarked Trails needs to be downloaded with git. You only need to install ‘git’, no other packages are needed. You might also want to go on and make a fork of Waymarked Trails where you work on your changes. In that case, the [Github guide](http://help.github.com/linux-set-up-git/#_set_up_ssh_keys) is good for setting up git. Do the “Set up SSH keys” and “Set up your info” parts and the part on how to make a fork.

### Python with SQLAlchemy and CherryPy

Waymarkedtrails is mostly written in Python. Note that Python 3 is required, older versions will not work. You need to install the Python base packages from Debian and in addition some modules in their latest version using the 'pip' tool.

    sudo apt-get install python3 python3-psycopg2 python3-shapely python3-pip python3-cairo python3-gi python3-gi-cairo gir1.2-pango-1.0 gir1.2-rsvg-2.0 python3-gdal python3-scipy python3-yaml

(python-yaml is used for the help pages, python-shapely, python-numpy and python-cairo are required by osgende which we install further on).

SQLAlchemy is an SQL toolkit. Waymarkedtrails uses the core implementation extensively to create and format SQL queries and access the database.

CherryPy is a slim WSGI websever framework that serves the API. In addition, Jinja2 is used to format the HTML pages and [webassets](https://github.com/miracle2k/webassets) allows to compress JavaScript and CSS into a more compact format. Finally, Babel is responsible for translation of the website.

Install add-ons:

    sudo pip3 install SQLAlchemy==1.0.8 GeoAlchemy2==0.2.5 SQLAlchemy-Utils CherryPy==3.8.0 Babel==2.2.0 Jinja2==2.8 Markdown==2.5.1 webassets==0.11.1 cssutils==1.0.1

### osgende and pyosmium

osgende is a collection of Python scripts used to process OSM data both when importing the data to postgresql and when CherryPy presents the data. You will need to install the scripts globally.

Install latest version of osgende:

    git clone --depth=1 https://github.com/lonvia/osgende.git
    sudo pip3 install osgende/

Install pyosmium (from [jessie-backports](https://backports.debian.org/Instructions/)):

    sudo apt-get install python3-pyosmium

### PostgreSQL and add-ons

PostgreSQL is the database used to serve information about the routes and render overlay tiles. The database is fed by data from OpenStreetMap which is processed with osgende. [Make sure your environment is UTF-8.](http://siddhi.blogspot.no/2011/08/setting-up-postgres-on-ubuntu-1004.html)

Install PostgreSQL:

    sudo apt-get install postgresql-9.4 postgresql-9.4-postgis postgresql-contrib

(Most of the extra packages are needed to make PostgreSQL "geoaware".)

## Set up the database

We are calling the database "planet", but you can name your database as you want, for example based on coverage area.

You will need two different users for PostgreSQL. The first needs superuser rights and is responsible for creating and updating the database. Normally, this should be your user login. The second user is used by apache/CherryPy to access the database in read-only mode.

Create both users for PostgreSQL:

    sudo su postgres
    createuser www-data
    createuser -s [you]
    exit

(FIXME: Should probably use `createuser -S` for www-data, or even be more specific to avoid interactive role questions.)

You can set up a password for the osm user, to make your DB more secure. Here we set it up in a way that all users can access the DB as this user, which is okay because it has very limited rights anyway and our database is not accessible from the outside.

Edit pg_hba.conf:

    sudo nano /etc/postgresql/9.4/main/pg_hba.conf

And add before local all all peer:

    # osm access
    local   all             osm                                     trust
    host    all             osm             127.0.0.1/32            trust

Restart PostgreSQL to take into account access changes:

    sudo service postgresql restart


Get the planet.osm.pbf or an extract for your area from [one of the mirrors](http://wiki.openstreetmap.org/wiki/Planet.osm):

    wget [URL/planet/osm.pbf]

## Install Waymarked Trails

Now we have prepared all the dependencies for WT and can download the code for Waymarked Trails itself. For testing and debugging you can clone the git repository into an arbitrary directory and test with the CherryPy development web server. For a production machine you'd probably want to use an Apache server. Here, we first test with the CherryPy server, and then set up Apache. In this guide we install to the home directory for testing, thus our WT install path will be `~/waymarked-trails-site`.

Download Waymarked Trails:

    git clone https://github.com/lonvia/waymarked-trails-site.git

Override the default settings by creating a new file `config/local.py` and let the static files and PNG tiles be served by waymarkedtrails.org for the first test:

    TILE_CACHE = ''
    TILE_BASE_URL = 'http://tile.waymarkedtrails.org'
    MEDIA_URL = 'http://static.waymarkedtrails.org/'
    DB_USER = [you]
    DB_NODESTORE = '/home/[you]/nodestore'

The nodestore is created as file of 32GB size.
Next you can import the pbf into a new database and create the PostgreSql-Indices:

    ./makedb.py -j 4 -f [dump.pbf] db import
    ./makedb.py db prepare

And you will need a country table. You should use the precomputed country tables from the Nominatim project like this:

    cd  /tmp
    git clone -n https://github.com/twain47/Nominatim --depth 1
    cd Nominatim
    git checkout HEAD data/country_osm_grid.sql
    
    psql -d planet -c "DROP table IF EXISTS country_osm_grid"
    psql -d planet -f data/country_osm_grid.sql
    psql -d planet -c "ALTER TABLE country_osm_grid ADD COLUMN geom geometry(Geometry,3857)"
    psql -d planet -c "UPDATE country_osm_grid SET geom=ST_Transform(geometry, 3857)"
    psql -d planet -c "ALTER TABLE country_osm_grid DROP COLUMN geometry"

And finally we can create the WaymarkedTrails tables in the database:

    cd ~/waymarked-trails-site
    ./makedb.py hiking create
    ./makedb.py hiking import

Test the frontend:

    WMT_CONFIG=hiking ./frontend.py

Now you can access the test site at `http://localhost:8080/` and see the route details from your own installation.

## Apache web server for static files
TODO: For production only?!

## Render your own tiles
TODO

## Update OpenStreetMap Data
If you have everything running so far, importing diffs into the database and updating the route tables is easy: You can configure the replication url to an mirror that has diffs for your extracted area and run `./makedb.py db update` followed by `./makedb.py hiking update`.

## Elevation profile

To make elevation profiles, you need a digital elevation model (DEM), see [[elevation profile preparation]] for more information.

Requirements:

    apt-get install python-gdal python-scipy python-pyproj
    pip install geojson