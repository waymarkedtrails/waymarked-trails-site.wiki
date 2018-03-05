Home
====

The Waymarked Trails project contains the source code for a collection of online maps showing waymarked trails of different kinds. Currently, there are six maps: [hiking](http://hiking.waymarkedtrails.org), [cycling](http://cycling.waymarkedtrails.org), [mountain biking](http://mtb.waymarkedtrails.org), [inline skating](http://skating.waymarkedtrails.org), [riding](http://skating.waymarkedtrails.org), and [winter sport slopes](http://slopemap.waymarkedtrails.org).

All these maps share a common code base which is available via git.

Documentation
------------

* [[Installation]]
* [[Translation]]

Requirements
------------

In order to install the route maps locally you need:
* Python >= 3.0
* [osgende framework](http://github.com/lonvia/osgende)
* python-psycopg2 >= 2.5
* to build the database:
  - mapnik3
  - python-cairo
  - python-gtk (for pango)

* to run the website
 - SQLAlchemy >= 1.0.8
 - GeomAlchemy
 - cherrypy 
 - python-markdown 
 - python-slugify

Translation Help Wanted
-----------------------

If you want to help translating the project, check the [translation page at Translatewiki](http://translatewiki.net/wiki/Translating:Waymarked_Trails) and/or contact [lonvia@denofr.de](mailto:lonvia@denofr.de).

Copyright
---------

All source code is available under a GPL license. 

The style file, HTML pages (except javascript) and images, are public domain ''where they are the work of Sarah Hoffmann''. Attribution would be appreciated but is not necessary. See READMEs in the subdirectories for details.