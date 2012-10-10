Waymarked Trails (WT) is a web application built on mostly standard UNIX
server applications (Linux, Apache, PostgreSQL, Python, Django). This guide should be pretty thorough, and is based on an installation on [Debian](http://www.debian.org/) Wheezy.

Most commands provided in the following will have to be done as a *super user*.
You become super user by prefixing your commands with `sudo `, or by changing to
the superuser with `sudo su`. You should also update your repository
information before starting installation with `apt-get update`.

Some values need to be customised by you, these have been wrapped with square brackets, f.
ex: `[mydomain.com]` (beware that there are also commands where the brackets are
part of the command and need to be preserved).

This guide is made for setting up one theme (hiking), you'll have to repeat some steps to set up for several themes.

FIXME: it isn't always clear which path you have / should have for a command

FIXME: Add index: create index idx_relation_member on relation_members(member_type,member_id);

## Hardware requirements

Waymarked Trails is made to work with very high amounts of data, depending on how big an area you want to cover. For the whole suite to work you will need a newer fast processor, fast disk with hundreds of GB of capacity and several GB RAM.

## General Debian / Linux server setup

  1. [Linode getting started](http://library.linode.com/getting-started)
  2. [Debian Linode security stack script](http://www.linode.com/stackscripts/view/?StackScriptID=165)
  3. [Debian security guide](http://www.debian.org/doc/manuals/securing-debian-howto)
  4. [Set up firewall](http://wiki.debian.org/iptables)
  5. [Django, Apache and mod_wsgi on Debian 6 (Squeeze)](http://library.linode.com/frameworks/django-apache-mod-wsgi/debian-6-squeeze)

## Various tools

    apt-get install osmosis git

Osmosis is used to convert the OpenStreetMap database dump and to facilitate subsequent updating.

WT [can be download as a tarball from Github](https://github.com/lonvia
/waymarked-trails-site/downloads). However, to keep the software up to date,
and/or contribute to it, git is recommended.

The [Github guide](http://help.github.com/linux-set-up-git/#_set_up_ssh_keys)
is good for setting up git. Do the “Set up SSH keys” and “Set up your info”
parts. You only need to install ‘git’, no other packages are needed. You might
also want to go on and make a fork of [Waymarked
Trails](https://github.com/lonvia/waymarked-trails-site) where you work on
your changes, the github guide will guide you through it.

## Python and Django

### Python

Python is the scripting language used to run Django. The base Python package
will already be installed, but we need the ‘pip’ tool to install the latest
Django version, and some extras needed further on.

Install required python tools:

    apt-get install python-pip python-docutils python-dev python-yaml python-shapely python-numpy python-cairo python-gtk2

(python-dev is needed by psycopg2 to be installed later on, python-yaml is used for the help pages, python-shapely, python-numpy and python-cairo are required by osgende which we install further on).

### Django

Django is the web framework used for serving the web pages. We also need Markdown for an easy-to-write, easy-to-read lightweight markup language used in Django to format text and make links, and
[django-localeurl](http://pypi.python.org/pypi/django-localeurl) which enables
simple URLs per locale, such as hiking.lonvia.de/ru.

Install Django:

    apt-get install python-django gettext

gettext is used by django for translation, and should have been a dependency of django.

Install add-ons:

    pip install django-localeurl markdown

## osgende

osgende is a collection of Python scripts used to process OSM data and both when importing the data to postgresql and when Django presents the data. You will need to install the scripts globally, but also keep the originals for later in the install process.

Install latest version of osgende:

    git clone --depth=1 https://github.com/lonvia/osgende.git
    pip install osgende/

## PostgreSQL and add-ons

PostgreSQL is the database used to serve information about the routes and render
overlay tiles. The database is fed by data from OpenStreetMap which is processed
with osgende.

Install PostgreSQL:

    apt-get install postgresql libgeos-dev postgresql-9.1-postgis postgresql-contrib libpq-dev

(Most of the extra packages are needed to make PostgreSQL "geoaware" and/or are requirements for software to be installed.)

Install latest psycopg2:

    pip install psycopg2

[Update paths to all system libraries](http://stackoverflow.com/questions/6850500/postgis-installation-
type-geometry-does-not-exist):

    ldconfig

## Mapnik

WT requires a version of Mapnik customised by @lonvia (see diff at below URL). As such we need to download the customised source, install dependencies, build and install Mapnik.

1. Download with git: `git clone https://github.com/lonvia/mapnik.git`

2. Install dependencies: `apt-get install libfreetype6-dev libxml2-dev libltdl-dev libpng-dev libtiff-dev libproj-dev libicu-dev libboost-dev libboost-system-dev libboost-filesystem-dev libboost-regex-dev libboost-thread-dev libboost-python-dev libboost-program-options-dev libsqlite3-dev`.

3. Configure, make and install [as described in the Mapnik docs](https://github.com/mapnik/mapnik/blob/master/INSTALL.md): `./configure && make && make install`.

## Install Waymarked Trails

FIXME: Make cloning of normal repository to user home directory (or vagrant directory when using vagrant first step. Testing with django after postgresql and the like, bare repository somewhere in between or after testing with django.

If you are installing for production/staging, you might want to use [these](http://stackoverflow.com/questions/3838727/git-post-receive-hook-for-website-staging) [guides](http://toroid.org/ams/git-website-howto) to setup a post-receive hook so that you can push your changes and have them automatically deployed. To push to a vagrant instance you need to [get the ssh config](https://groups.google.com/forum/?fromgroups=#!topic/vagrant-up/B5WIfDcIRtE), and [configure ssh to use the insecure key](http://superuser.com/questions/232373/tell-git-which-private-key-to-use).

Now we have prepared all the dependencies for WT and can download the code for Waymarked Trails itself.
For testing and debugging you can clone the git repository into an arbitrary folder and run django-admin to start a webserver at port 8000 (see next major paragraph). For a production machine you'd probably want to use an apache server and install WT inside `/srv/www` or `/var/www` ([we'll use `/srv` because it is independent of the package manager](http://www.eyrie.org/~eagle/notes/debian/server.html)):

Make your bare repository to push to:

    git clone --bare https://github.com/lonvia/waymarked-trails-site.git

Prepare installation directory:

    mkdir -m 2775 -p /srv/www/wt-test

Own the new directory:

    chown -R [youruser].[yourgroup] /srv/www/wt-test

The git repository of WT does not contain the compiled locales necessary for internationalisation to work (see [[Translation]]), an therefore we will compile the locales as the last step in the post-receive hook.

Add the hook (FIXME: This is too long now, should go in file):

    cat > hooks/post-receive
    #!/bin/sh
    GIT_WORK_TREE=/srv/www/wt-test git checkout -f
    cd /srv/www/wt-test/django
    django-admin compilemessages
    sudo /etc/init.d/apache2 restart
    chmod +x hooks/post-receive
    
(FIXME: Is this necessary?) Set up git to ignore file permission changes:

    git config core.filemode false

(FIXME: We need another step where you make your local or local on server repository) If you’ve installed from your fork, you can add remote (“upstream") for the main
repository to your local repository, so:

    git remote add upstream git@github.com:lonvia/waymarked-trails-site.git

### Edit settings

You should look through and edit `django/src/routemap/common/settings.py` and
the settings files for those route categories that you are going to use.
You can define your own local common (FIXME: not route category spcific settings?) settings in 
`django/src/routemap/common/settings_local.py` to prevent conflict when upgrading WT.
Although the [secret key](https://docs.djangoproject.com/en/1.4/ref/settings
/#secret-key) is only needed when the admin interface is enabled, django
will complain, and you might need it in the future. You may generate a random
40 character string like so:

    < /dev/urandom tr -dc [:graph:] | head -c40

### Write fake update date

Normally the correct update date is written by the script that extracts data
from OSM, but as that part isn't covered by this guide yet, we make a fake date stamp:

    echo 2011-11-11T11:11:11Z > /srv/www/wt-test/last_update

### Set up the databases

Create super users for PostgreSQL, including [you]r user:

    sudo su postgres
    createuser -s osm
    createuser -s [you]
    exit

Allow yourself access to the DB as osm by adding the following lines to
‘/etc/postgresql/9.1/main/pg_hba.conf’ and commenting out the first default rule (`#local    all        all    peer`, FIXME: This is likely to be bad advice):

    # osm access
    local   all             osm                                     trust
    host    all             osm             127.0.0.1/32            trust

Restart PostgreSQL to take into account access changes:

    /etc/init.d/postgresql restart

Get the planet.osm or an extract for your area from [one of the mirrors](http://wiki.openstreetmap.org/wiki/Planet.osm) (you can get the .pbf version, but will then have to convert it to XML using osmosis. Output can be piped directly).:

    wget [URL]

Import planet/excerpt using osgende:

Because of ON_ERROR_STOP=1 these commands will abort as soon as there is an
error (which there will hopefully not be). If you do something wrong here you
can drop the planet database (`dropdb [mydb]` using the `postgres` user (FIXME: Cumbersome way to handle authentication)) and start over again at `createdb`.

    cd osgende/tools/dumper
    createdb -U osm planet
    psql -v ON_ERROR_STOP=1 -U osm -d planet -f /usr/share/postgresql/9.1/contrib/postgis-1.5/postgis.sql
    psql -v ON_ERROR_STOP=1 -U osm -d planet -f /usr/share/postgresql/9.1/contrib/postgis-1.5/spatial_ref_sys.sql
    psql -v ON_ERROR_STOP=1 -U osm -d planet -f schema_setup.sql
    osmosis --read-pbf file=[your_download.pbf] --write-xml file=- | python import_osm.py -d planet -u osm -t /tmp
    psql -v ON_ERROR_STOP=1 -U osm -d planet -f index_setup.sql
    psql -U osm -d planet
        CREATE SCHEMA admin;
        CREATE SCHEMA hiking;
        CREATE EXTENSION pg_trgm;
        \q

From osmosis 0.41 you can speed up the .pbf import by using `--read-pbf-fast` with `workers=4` according to how many processor cores you have available on your hardware.

(FIXME: Can the psql commands above be merged into one command?)

Create the derived tables:

    cd waymarked-trails/db/src
    PYTHONPATH=. python makedb.py -d [mydb] -u osm admin create
    PYTHONPATH=. python makedb.py -d [mydb] -u osm hiking create
    PYTHONPATH=. python makedb.py -d [mydb] -u osm -j 4 hiking import

The "-j" option on the last command specifies number of threads, which you should adjust to the number of processor cores available to you. You may list your number of cores so:

    grep processor /proc/cpuinfo | wc -l

Create the map tiles:

    mkdir /var/www/tiles/hiking
    cd osgende/tools/mapnik/

If you have you have used a name other than "planet" on your database, you need to specify it in db/styles/inc/datasource.inc:

    nano waymarkedtrails-site/db/styles/inc/datasource.inc

Render tiles:

    python mapgen.py -j 4 -r -d [mydb] -u osm -z 0-17 -c hiking.defstyle waymarkedtrails-site/db/styles/hikingmap.xml /var/www/tiles/hiking/

# Testing your setup

If everything is set up correctly you should now be able to test your setup
with the Django built in web server on port 8000:

    PYTHONPATH=/srv/www/[mydomain.com]/django/src:/srv/www/[mydomain.com]/django/contrib django-admin.py runserver --settings=routemap.hiking.settings 0.0.0.0:8000

The built in webserver will take into account changes you do to the code
immediately, and you should be able to run it without being root. 
Tiles are served from open

# Apache Server setup

See [Apache 2 webserver on Debian 6](http://library.linode.com/web-
servers/apache/installation/debian-6-squeeze) for basic Apache setup.

WT provides apache configuration files, but can be used with other web servers
supported by Django (for example Nginx), and tested with the Python testing
web server. Apache with python and
[mod_wsgi](https://docs.djangoproject.com/en/1.4/topics/install/#install-
apache-and-mod-wsgi) support is used in this guide.

### Install Apache

Install Apache and support packages:

    apt-get install apache2 libapache2-mod-python libapache2-mod-wsgi

Linode users can tune Apache according to [“Hosting a Website” linode
guide](http://library.linode.com/hosting-website#sph_optimizing-apache-
for-a-linode-512).

### Set up apache

You need to configure Apache for your site, the more common way is to set up a
Virtual Environment. Base your configuration on the [Django, Apache, mod_wsgi
guide](http://library.linode.com/frameworks/django-apache-mod-wsgi/debian-6-squeeze) and be sure to use the following line where you call
upon the apache settings distributed with WT:

    WSGIScriptAlias / /srv/www/[mydomain.com]/django/apache/django_hiking.wsgi

To serve your own tiles you also need to add rewrite rules (the directories of higher zoomlevels are split to avoid having too many files per subdirectory) and alias for the tiles (since they are outside django directories) to the virtual environment.

The default WT configuration assumes that each route category (hiking,
cycling, etc.) has their own sub-domain (hiking.waymarkedtrails.org, cycling.waymarkedtrails.org,
etc.), and thus you’d need to set up a virtual environment for each category.

Disable default config:

    a2dissite default

Enable your virtual environment config:

    a2ensite [mydomain.com]

Your regular Apache setup should also be working by now:

    /etc/init.d/apache2 reload (or ‘start’, if it was off).

# Optional/new features

## Updates

(FIXME: To be done)

Set up osmosis for diffs:

    mkdir osmdiffs
    osmosis --rrii workingDirectory=osmdiffs

Change to desired interval (minutely, hourly or daily):

    nano osmdiffs/configuration.txt

Make and state file (state.txt) for your initial database at [toolserver.org](http://toolserver.org/~mazder/replicate-sequences/)

Make diff file from last state:

    osmosis --rri osmdiffs --simc --wxc diffile.osc

Do the update:

    python osgende/tools/dumper/import_osm.py -d [mydb] -u osm -m 10000000 -t /tmp diffile.osc
    cd waymarkedtrails-site/db/src
    python makedb.py -j 4 -d [mydb] -u osm hiking update
    python osgende/tools/mapnik/mapgen.py -j 4 -r -d [mydb] -u osm -z 0-17 -q hiking.defstyle -c hiking.changed_objects waymarkedtrails-site/db/styles/hikingmap.xml /var/www/tiles/hiking/

Add timestamp to last_update:

    grep timestamp osmdiffs/state.txt | sed 's:timestamp=::;s:\\::g' > waymarkedtrails-site/last_update
    
## Elevation profile

To make elevation profiles, you need a digital elevation model (DEM), see [[elevation profile preparation]] for more information.

Requirements:

    apt-get install python-gdal python-scipy python-matplotlib python-pyproj
    pip install geojson

(FIXME: is there a debian package for geojson?)

(FIXME) Matplotlib also needs to write its settings somewhere, and since it will be run by the apache user (when using apache) you'll either need to set MPLCONFIGDIR to a writable directory or simply create /var/www/.matplotlib and make it writable for www-data.