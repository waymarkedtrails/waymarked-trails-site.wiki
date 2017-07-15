[Docker](https://docker.com) is a virtualized environment that allows you to run software without altering your system permanently.
The software runs in so called containers that are easy to setup and tear down. It makes setting up a
development environment for Waymarked Trails much easier. The development environment consists of a
container with a PostgreSQL database to store the data and a container with Python/CherryPy and NginX to preview the site.

## Prerequisites

Docker is available for Linux, macOS and Windows. [Install](https://www.docker.com/get-docker) the software in order
to be able to run Docker containers. You also need Docker Compose, which should be available once you installed
Docker itself. Otherwise you need to [install Docker Compose manually](https://docs.docker.com/compose/install/).

## Quick start

If you are eager to get started here is an overview over the necessary steps.
Read on below to get the details.

* Download OpenStreetMap data in osm.pbf format to a file `data.osm.pbf` and place it within the waymarked-trails-site directory.
* `docker-compose up import` to import the data (only necessary the first time or when you change the data file)
* `docker-compose up waymarkedtrails` to run web and app server
* Ctrl+C to stop the web and app server
* `docker-compose stop db` to stop the database container

## Importing data

Waymarked Trails needs a database populated with OSM data to work. You first need a data file to import.
It's probably easiest to grab an PBF of OSM data from [Mapzen](https://mapzen.com/data/metro-extracts/) or [Geofabrik](http://download.geofabrik.de/).
Once you have that file put it into the waymarked-trails-site directory and run `docker-compose up import` in this directory.
This starts the PostgreSQL container (downloads it if it not exists) and starts a container that runs the necessary scripts to populate the database.
The container is built the first time you run that command if it not exists.
At startup of the container the script `docker-startup.sh` which does the database work.

## Running the site

After you have the necessary data available you can start the web and app server. First you need a local configuration file
which is placed in `config/local.py`. It should contain the following:

```
TILE_CACHE = ''
TILE_BASE_URL = 'http://tile.waymarkedtrails.org'
DB_USER = 'postgres'
DB_RO_USER = 'postgres'
```

After that you run `docker-compose up waymarkedtrails` in the waymarked-trails-site directory.
This starts a container with nginX/CherryPy and also starts the PostgreSQL database container if it is not already running.
The container is built the first time you run that command if it not exists.
At startup of the container the script `docker-startup.sh` is invoked which patches the nginX config (`config/nginx.default`) and starts CherryPy and nginX.
If you have to customize anything, you can do so in the script and the nginX configuration.

After startup is complete you can browse to [http://localhost](http://localhost) to view the site.
By pressing Ctrl+C on the command line you can stop the container.
The PostgreSQL database container is still running then (you can check with `docker ps`).
If you want to stop the database container as well you can do so by running `docker-compose stop db` in the waymarked-trails-site directory.