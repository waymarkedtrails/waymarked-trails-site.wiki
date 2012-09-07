If you would like to add an elevation profile to each route, then please make sure createElevationProfile(osmid) is called in showRouteInfo() in the file Routes.js.

## Install dependencies

## Create elevation DEM data
The elevation profiles is tested with ASTER data. You can download ASTER data at:
http://www.gdem.aster.ersdac.or.jp/search.jsp

After downloading the area you need to reproject all the tiles to Spherical Mercator projection. That is the same projection used in the map of Waymarked Trails. You can use [GDAL](http://www.gdal.org) for this:

_gdalwarp -s_srs EPSG:4326 -t_srs EPSG:900913 old.tif new.tif_ (ref http://gdal.org/gdalwarp.html)

After reprojecting all images you might want to merge the files together to one file:

_ls -1 *.tif > tiff_list.txt_ <br>
_gdal_merge.py  -v -o merged_image.tif --optfile tiff_list.txt_

Make sure you don't merge the images to files larger then 200-500 Mb. 

Finally you need to add the result files to av virtual file:

gdalbuildvrt new_virtual_file.vrt *.tif

This virtual files together with all the TIF-files should reside in the same directory and the virtual file needs to be referenced from the ELEVATION_PROFILE_DEM settings. 