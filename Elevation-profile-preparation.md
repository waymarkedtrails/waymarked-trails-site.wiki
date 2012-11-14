The elevation profile is turned off by default. If you want to add it you need to set SHOW_ELEV_PROFILE=True

## Software requirements
For running the elevation profile you will need the following Python packages:

* shapely
* matplotlib
* geojson
* numpy
* scipy
* gdal

These have all been installed if you have followed the installation guide, and most can be installed with apt-get, if not with pip.

## Create elevation DEM data
The elevation profiles are tested with ASTER elevation data. You can download ASTER data at:
http://www.gdem.aster.ersdac.or.jp/search.jsp

After downloading the area you need to reproject all the tiles to Spherical Mercator projection, which is the projection used on Waymarked Trails. We use [GDAL](http://www.gdal.org) for this:

    gdalwarp -s_srs EPSG:4326 -t_srs EPSG:900913 old.tif new.tif

(see [gdal.org](http://gdal.org/gdalwarp.html))

After reprojecting all images you might want to merge the files together to one file:

```
ls -1 *.tif > tiff_list.txt
gdal_merge.py -v -o merged_image.tif --optfile tiff_list.txt
```

Make sure you don't merge the images to files larger then 200-500 Mb. 

Finally you need to add the result files to a virtual file:

    gdalbuildvrt new_virtual_file.vrt *.tif

The vrt files together with all the tif files should reside in the same directory and the vrt file needs to be referenced from the ELEVATION_PROFILE_DEM setting. 

## Settings 
To turn on the elevation profile set SHOW_ELEV_PROFILE to True. Make sure that createElevationProfile(osmid) is called in showRouteInfo() in the file Routes.js.

## Caching
All elevation profiles are cached to file by default. You can set the caching directory by changing CACHES in the settings file. When updating the database all changed relations triggers a delete of the cache for this relation. However, you might need to set the correct permissions on the cache directory so the user you use to update the database can delete from the cache directory. 

Caching can also be set to something [other](https://docs.djangoproject.com/en/dev/topics/cache/#setting-up-the-cache) than file based caching. 