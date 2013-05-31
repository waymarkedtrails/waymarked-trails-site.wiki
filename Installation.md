Waymarked Trails (WT) is a web application built on mostly standard UNIX
server applications (Linux, Apache, PostgreSQL, Python, Django). This guide should be pretty thorough, and is based on an installation on [Debian](http://www.debian.org/) Wheezy.

Most commands provided in the following will have to be done as a *super user*.
You become super user by prefixing your commands with `sudo `, or by changing to
the superuser with `sudo su` (FIXME: Include sudo in the commands instead). You should also update your system package repository
information before starting installation with `apt-get update`.

This guide is made for setting up one theme (hiking), you'll have to repeat some steps to set up for several themes.

(FIXME: Canonical WT directory, first ~/waymarked-trails-site, then /srv/www/waymarked-trails-site, or /var/www....)

## Hardware requirements

Waymarked Trails is made to work with very high amounts of data, depending on how big an area you want to cover. For the whole suite to work you will need a newer fast processor, fast disk with hundreds of GB of capacity and several GB RAM. However, if you have time to wait for a database import, and do not need to create your own tiles a small server slice or older computer will do.

## General Debian / Linux server setup

  1. [Linode getting started](http://library.linode.com/getting-started)
  2. [Debian Linode security stack script](http://www.linode.com/stackscripts/view/?StackScriptID=165)
  3. [Debian security guide](http://www.debian.org/doc/manuals/securing-debian-howto)
  4. [Set up firewall](http://wiki.debian.org/iptables)
  5. [Django, Apache and mod_wsgi on Debian 6 (Squeeze)](http://library.linode.com/frameworks/django-apache-mod-wsgi/debian-6-squeeze)

## Install required software

(FIXME: Install with pip install -r requirements.txt from requirements page, perhaps shorten install section in general by also doing one apt-get install?)

    apt-get install osmosis git

Osmosis is used to convert the OpenStreetMap database dump and to facilitate subsequent updating.

Waymarked Trails needs to be downloaded with git.
You only need to install ‘git’, no other packages are needed. You might
also want to go on and make a fork of [Waymarked
Trails](https://github.com/lonvia/waymarked-trails-site) where you work on
your changes. In that case, the [Github guide](http://help.github.com/linux-set-up-git/#_set_up_ssh_keys)
is good for setting up git. Do the “Set up SSH keys” and “Set up your info”
parts and the part on how to make a fork.

### Python and Django

#### Python

Python is the scripting language used to run Django. The base Python package
will already be installed, but we need the ‘pip’ tool to install the latest
Django version, and some extras needed further on.

Install required python tools:

    apt-get install python-pip python-docutils python-dev python-yaml python-shapely python-numpy python-cairo python-gtk2

(python-dev is needed by psycopg2 to be installed later on, python-yaml is used for the help pages, python-shapely, python-numpy and python-cairo are required by osgende which we install further on).

#### Django

Django is the web framework used for serving the web pages. We also need Markdown for an easy-to-write, easy-to-read lightweight markup language used in Django to format text and make links, and
[django-assets](https://github.com/miracle2k/django-assets)/[webassets](https://github.com/miracle2k/webassets) as well as [yuicompressor](http://yui.github.com/yuicompressor/) which allows to compress JavaScript and CSS into a more compact format.

Install Django:

    apt-get install python-django gettext

gettext is used by django for translation, and should have been a dependency of django, but for now we need to install it manually.

Install add-ons:

    pip install markdown django-mobile django-assets yuicompressor

Django-assets will require its own cache directory. You can easily make it yourself and give apache ownership with:

    cd ~/waymarkedtrails-site/static
    mkdir .webassets-cache
    chown www-data:www-data .webassets-cache

Or you can set other [cache options for django-assets](http://elsdoerfer.name/docs/django-assets/settings.html#django_assets.settings.ASSETS_CACHE).

### osgende

osgende is a collection of Python scripts used to process OSM data both when importing the data to postgresql and when Django presents the data. You will need to install the scripts globally, but also keep the installation directory for later in the install process.

Install latest version of osgende:

    git clone --depth=1 https://github.com/lonvia/osgende.git
    pip install osgende/

### PostgreSQL and add-ons

PostgreSQL is the database used to serve information about the routes and render
overlay tiles. The database is fed by data from OpenStreetMap which is processed
with osgende. [Make sure your environment is UTF-8](http://siddhi.blogspot.no/2011/08/setting-up-postgres-on-ubuntu-1004.html).

Install PostgreSQL:

    apt-get install postgresql libgeos-dev postgresql-9.1-postgis postgresql-contrib libpq-dev

(Most of the extra packages are needed to make PostgreSQL "geoaware" and/or are requirements for software to be installed.)

Install latest psycopg2:

    pip install psycopg2

[Update paths to all system libraries](http://stackoverflow.com/questions/6850500/postgis-installation-
type-geometry-does-not-exist):

    ldconfig

## Install Waymarked Trails

Now we have prepared all the dependencies for WT and can download the code for Waymarked Trails itself.
For testing and debugging you can clone the git repository into an arbitrary directory and test with the django development web server. For a production machine you'd probably want to use an Apache server. Here, we first test with the django server, and then set up Apache. In this guide we install to the home directory for testing, thus our WT install path will be `~/waymarked-trails-site`.

Download Waymarked Trails:

    git clone https://github.com/lonvia/waymarked-trails-site.git

### Set up the database

We are calling the database "planet", but you can name your database as you want, for example based on coverage area.

You will need two different users for PostgreSQL. The first needs superuser rights and is responsible for creating and updating the database. Normally, this should be your user login. The second user is used by apache/django to access the database in read-only mode.

Create both users for PostgreSQL:

    sudo su postgres
    createuser osm
    createuser -s [you]
    exit

(FIXME: Should probably use `createuser -S` for osm, or even be more specific to avoid interactive role questions.)

You can set up a password for the osm user, to make your DB more secure. Here we set it up in a way that all users can access the DB as this user, which is okay because it has very limited rights anyway and our database is not accessible from the outside. Edit `/etc/postgresql/9.1/main/pg_hba.conf`:

    # osm access
    local   all             osm                                     trust
    host    all             osm             127.0.0.1/32            trust

Make sure to add these lines _before_ `local    all        all    peer`.

Restart PostgreSQL to take into account access changes:

    service postgresql restart

Get the planet.osm or an extract for your area from [one of the mirrors](http://wiki.openstreetmap.org/wiki/Planet.osm) (you can get the .pbf version, but will then have to convert it to XML using osmosis. Output can be piped directly):

    wget [URL]

Import planet/excerpt using osgende:

If you have a PBF file, import with:

    osmosis --read-pbf file=[your_download.pbf] --write-xml file=- | osgende-import -d planet -ci -t /tmp

From osmosis 0.41 you can speed up the .pbf import by using `--read-pbf-fast` with `workers=4` according to how many processor cores you have available on your hardware.

If you have XML (.osm) input then do:

    osgende-import -d planet -ci -t /tmp [your_download.osm]

Next set up a few additional indices and rights:

    cd ~/waymarked-trails-site/db
    psql -v ON_ERROR_STOP=1 -d planet -f sql/prepare_indices.sql
    psql -d planet -c 'GRANT SELECT ON relations, ways, nodes, relation_members, spatial_ref_sys TO osm'

Create the derived tables:

    cd ~/waymarked-trails-site/db/src
    PYTHONPATH=. python makedb.py -d planet -U osm admin create
    PYTHONPATH=. python makedb.py -d planet -U osm hiking create
    PYTHONPATH=. python makedb.py -d planet admin import
    PYTHONPATH=. python makedb.py -d planet -j 4 hiking import

The "-j" option on the last command specifies number of threads, which you should adjust to the number of processor cores available to you. You may list your number of cores with `grep processor /proc/cpuinfo | wc -l`

### Edit settings

You should look through and edit `config/siteconfig.py` and
the settings files for those route categories that you are going to use in `django/src/routemap/sites/settings`.
You can define your own local common (FIXME: what about route category specific settings?) settings in 
`config/siteconfig_local.py` to prevent conflicts when upgrading WT.
Although the [secret key](https://docs.djangoproject.com/en/1.4/ref/settings
/#secret-key) is only needed when the admin interface is enabled, django
will complain, and you might need it in the future. You may generate a random
40 character string like so (FIXME: This command can give troublesome keys that need to be escaped or changed):

    < /dev/urandom tr -dc [:graph:] | head -c40

### Make update stamp

Normally the correct update date is written by the script that updates the database, which isn't part of the software package, so to begin we manually make a date stamp (use the date of the database dump you downloaded):

    echo 2011-11-11T11:11:11Z > last_update

## Test your setup

If everything is set up correctly you should now be able to test your setup
with the Django built in web server on port 8000:

    cd django/src/routemap
    python manage.py runserver hiking

The built in webserver will take into account changes you do to the code
immediately, and you should be able to run it without being root. 

## Set up for production

A production environment requires some more software and setup such as a proper web server, a mechanism to push changes, and a mechanism for updating the route database.

### Prepare website directory

We'll set up your installation so that you can push changes to it with git (see [stackoverflow.com] (http://stackoverflow.com/questions/3838727/git-post-receive-hook-for-website-staging) and [toroid.org](http://toroid.org/ams/git-website-howto) for reference):

Make your bare repository to push to (from home directory):

    git clone --bare waymarked-trails-site

Prepare installation directory:

    mkdir -m 2775 -p /srv/www/wt-test

Own the new directory:

    chown -R [youruser].[yourgroup] /srv/www/wt-test

Add a post-receive hook so that the website is updated after we push:

    cat > waymarked-trails-site.git/hooks/post-receive
    #!/bin/sh
    GIT_WORK_TREE=/srv/www/wt-test git checkout -f
    cd /srv/www/wt-test/django
    django-admin compilemessages
    sudo service apache2 reload
    
    chmod +x waymarked-trails-site.git/hooks/post-receive
    
The git repository of WT does not contain the compiled locales necessary for internationalisation to work (see [[Translation]]), and therefore they are compiled in the post-receive hook.

Set up git to ignore file permission changes (FIXME: Is this necessary?):

    git config core.filemode false

You can now set up your bare repository (in your home directory) as remote, and each time you push to it, it will update the website directory and reload the web server. You can either use the repository that you cloned for such purposes, or delete it.

### Apache web server

See [Apache 2 webserver on Debian 6](http://library.linode.com/web-
servers/apache/installation/debian-6-squeeze) for basic Apache setup.

WT provides apache configuration files, but can be used with other web servers
supported by Django (for example Nginx). Apache with python and
[mod_wsgi](https://docs.djangoproject.com/en/1.4/topics/install/#install-
apache-and-mod-wsgi) support is used in this guide.

Install Apache and support packages:

    apt-get install apache2 libapache2-mod-python libapache2-mod-wsgi

#### Set up apache

You need to configure Apache for your site, the more common way is to set up a
Virtual Environment. Base your configuration on the [Django, Apache, mod_wsgi
guide](http://library.linode.com/frameworks/django-apache-mod-wsgi/debian-6-squeeze) and be sure to use the following lines where you call upon the apache settings distributed with WT:

    WSGIDaemonProcess hiking
    WSGIProcessGroup hiking
    WSGIScriptAlias / /var/www/waymarkedtrails-site/django/src/routemap/sites/wsgi.py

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

### Turn off debugging and serving static media

For production, you'd want to turn off debugging both to speed things up and not expose your users to too many technical details. Before you turn it off though, you have to set up serving of your static files, which will not be handled by django after debugging is turned off.

The simplest way to serve static media is to set it up on a dedicated (sub)domain. Assuming you have a domain static.domain.com, set up a virtual environment in apache as follows:

    <VirtualHost *:80>
        ServerAdmin you@domain.com
        ServerAlias static.domain.com

        DocumentRoot /var/www/sites/waymarkedtrails-site/static
        <Directory /var/www/sites/waymarkedtrails-site/static>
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

Finally, you need to point your installation to the right URL. Add the following directive to ``config/siteconfig_local.py``:

    MEDIA_URL = 'http://static.domain.com'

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

Note that if you are to render tiles with Chinese or Korean characters you also need to install ````fonts-arphic-bkai00mp fonts-arphic-bsmi00lp fonts-arphic-gbsn00lp fonts-arphic-gkai00mp fonts-baekmuk````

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