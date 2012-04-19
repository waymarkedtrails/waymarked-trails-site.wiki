Home
====

The Waymarked Trails project contains the source code for a collection of online maps showing waymarked trails of different kinds. Currently, there are four maps: [hiking](http://hiking.lonvia.de), [cycling](http://cycling.lonvia.de), [mountain biking](http://mtb.lonvia.de), [inline skating](http://skating.lonvia.de).

All these maps share a common code base which is available via git.

Requirements
------------

In order to install the routes maps locally you need:

* for building the database:
  - osgende framework
  - Mapnik (a recent trunk version, with the placement hack)
  - Python-Magick 

* for running the website
 - Django (>=1.2.3) 
 - django-localeurl 
 - python-markdown 

Translation Help Wanted
-----------------------

If you want to help translating the project, check the [translation page](https://github.com/lonvia/waymarked-trails-site/wiki/Translation) and/or contact lonvia@denofr.de.

Copyright
---------

All source code is available under a GPL license. 

The style file, HTML pages (except javascript) and images, are public domain ''where they are my own work''. Attribution would be appreciated but is not necessary. See READMEs in the subdirectories for details.

.. _`osgende framework`: http://github.com/lonvia/osgende
.. _`placement hack`: http://dev.lonvia.de/misc/placement_hack.diff