Waymarked Trails (WT) is a web application built on mostly standard UNIX
server applications (Linux, Apache, PostgreSQL, Python, Django). This guide should be pretty thorough, and is based on an installation on [Debian](http://www.debian.org/) Jessie.

You should update your system package repository
information before starting installation with `sudo apt-get update`.

This guide is made for setting up one theme (hiking), you'll have to repeat some steps to set up for several themes.

## Hardware requirements

Waymarked Trails is made to work with very high amounts of data, depending on how big an area you want to cover. The site currently is run on a server with 64 RAM and needs around 160 GB hard disk space. However, if you have time to wait for a database import, and do not need to create your own tiles a small server slice or older computer will do.

TODO continue
    
## Elevation profile

To make elevation profiles, you need a digital elevation model (DEM), see [[elevation profile preparation]] for more information.

Requirements:

    apt-get install python-gdal python-scipy python-pyproj
    pip install geojson