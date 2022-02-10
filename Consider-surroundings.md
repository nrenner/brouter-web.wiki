# Consider surroundings for routing

## User requests

- [Aktuell ist OSM ist für Rad-Routing in den Städten nicht arg hilfreich / users: Germany / OpenStreetMap Forum](https://forum.openstreetmap.org/viewtopic.php?id=65250)
  > separat kartierte Radwege sind ein Problem

  > Es ist mächtig kompliziert zu beachten dass diese Wege eigentlich an großen Verkehrstraßen laufen und 1000 Einmündungen kreuzen. Aus den Tags des Weges allein kann man nicht wissen dass dieser parallel zu einer richtig dicken highway=primary etc ist. Diese Wege sehen in erster Linie nicht anders aus als ein schöner isolierter Radweg im Park oder am Fluss entlang.
  - [`is_sidepath`](https://wiki.openstreetmap.org/wiki/Proposed_features/Key:is_sidepath) very low usage ([taginfo](https://taginfo.openstreetmap.org/keys/is_sidepath#overview)), without highway classification (no uses of `is_side_path_of`)
- [Java-Bibliotheken für Routing gesucht / users: Germany / OpenStreetMap Forum](https://forum.openstreetmap.org/viewtopic.php?pid=264069#p264069)
  > Umgebung/POIs, z.B. "im Wald", "am Wasser entlang", Aussichtspunkte

  (me, 8 years ago)
- [feature proposition: cycleway linked to roads - BRouter Group](https://groups.google.com/forum/#!msg/osm-android-bikerouting/l16BSJD2ro0/I26gEa1rDAAJ)
- [routing through green/calm areas - BRouter Group](https://groups.google.com/forum/#!msg/osm-android-bikerouting/zkWJbT2tTkQ/cP61fsBpAwAJ)
- [Avoid Areas? · #319](https://github.com/nrenner/brouter-web/issues/319) - avoid ways within `boundary=protected_area`

## Resources

- [Quantifying scenic areas using crowdsourced data](http://journals.sagepub.com/doi/pdf/10.1177/0265813516687302)
- [POI/ROI Discovery using Flickr geotagged photos](http://k1z.blog.uni-heidelberg.de/2018/03/17/poiroi-discovery-using-flickr-geotagged-photos/)
- [Reducing stress by avoiding noise with ‘Quiet Routing’ in OpenRouteService](http://k1z.blog.uni-heidelberg.de/2017/07/10/reducing-stress-by-avoiding-noise-with-quiet-routing-in-openrouteservice/)
- [Introducing Healthy Routing preferring Green Areas with OpenRouteService](http://giscienceblog.uni-hd.de/2017/07/03/healthy-routing-prefering-green-areas-added-to-openrouteserviceorg/)
- [A System for Generating Customized Pleasant Pedestrian Routes Based on OpenStreetMap Data](https://www.mdpi.com/1424-8220/18/11/3794)
- [The Shortest Path to Happiness: Recommending Beautiful, Quiet, and Happy Routes in the City](http://arxiv.org/abs/1407.1031)
  - source: [Forget the Shortest Route Across a City; New Algorithm Finds the Most Beautiful (MIT Technology Review)](http://www.technologyreview.com/view/528836/forget-the-shortest-route-across-a-city-new-algorithm-finds-the-most-beautiful/?utm_campaign=socialsync&utm_medium=social-post&utm_source=twitter)
- [Ist die Schönheit der Landschaft errechenbar? – Entwicklung einer Methode zur flächendeckenden Vorbewertung des Landschaftsbildes](http://www.agit.at/php_files/myagit/papers/2010/7909.pdf) - (no longer online?)
- [Quiet route planning for pedestrians in traffic noise polluted environments (GIScience)](http://k1z.blog.uni-heidelberg.de/2020/07/15/quiet-route-planning-for-pedestrians-in-traffic-noise-polluted-environments/)
- [Lärmlayer? (OSM Forum Germany)](https://forum.openstreetmap.org/viewtopic.php?id=70117)
- [How Trail Router works - Green routing](https://trailrouter.com/blog/how-trail-router-works/#green-routing)
- [Mapping the bicycle environment](https://www.bicycleuserexperience.com/post/mapping-the-bicycling-environment)



## Example applications

### Proprietary

- [Trail Router](https://trailrouter.com/)
- [Walks.IO](http://walks.io/)

### Open Source

- [Openrouteservice](https://github.com/GIScience/openrouteservice) ([web](https://maps.openrouteservice.org)) - Fußgänger > Weitere Einstellungen; GPL/LGPL License, incompatible with MIT


## OSM to geometry

- [Osmium](https://osmcode.org/libosmium/manual.html#creating-geometries)
- [osm4j-geometry](https://github.com/topobyte/osm4j-geometry) ([osm4j](http://www.jaryard.com/projects/osm4j/index.html)) - JTS
- [osmosis-simplifyways](https://github.com/podolsir/osmosis-simplifyways)

### OSM multipolygons

- Osmium
- Imposm/osm2pgsql: shp/GeoJSON (see also Mapzen Metro Extracts - directly or via DB?)
- JOSM class


## Spatial operations

### Open source libs and tools

- [JTS Topology Suite](https://github.com/locationtech/jts) ([old site](http://tsusiatsoftware.net/jts/main.html))
  - [Esri/geometry-api-java: The Esri Geometry API for Java](https://github.com/Esri/geometry-api-java)
- [GeoSpace microservice](https://github.com/socrata-platform/geospace) (for Socrata SODA Server, archived)
  - [Efficient Streaming Vector Processing in Scala at Socrata](https://www.youtube.com/watch?v=vUCS44aiGpY&index=47&list=PLWW0CjV-TafaJlkE6Zq4OgXgb04TQfNiR) - JTS point in polygon, PreparedGeometry, compact coordinate storage


### Resources

- [Biking Directions With OSRM’s New External Data Support](https://www.mapbox.com/blog/osrm-using-external-data/)
- [systemed: Normalising OpenStreetMap tag ambiguities by location](http://blog.systemed.net//post/9) - regional track access differences by country polygon, path surface guessing by built-up area polygons (osm2pgsql, OSRM)
- [How to do geographic operations (intersect) on OSM XML? - GIS SE](https://gis.stackexchange.com/questions/100196/how-to-do-geographic-operations-intersect-on-osm-xml)
- [Walks.IO presentation](https://t.co/pSP51IuNud) -  
  "Initially used PostGIS, but that was too slow. So implemented a JTS based RTree server in Java".
- [How to get predominant land use for given area? / Questions and Answers / OpenStreetMap Forum](https://forum.openstreetmap.org/viewtopic.php?id=24738)
- [How Trail Router works - Green routing](https://trailrouter.com/blog/how-trail-router-works/#green-routing)
  ```
  SELECT
      l.osm_id,
      sum(
          st_area(st_intersection(ST_Buffer(l.way, 30), p.way))
          /
          st_area(ST_Buffer(l.way, 30))
      ) as green_fraction
  FROM planet_osm_line AS l
  INNER JOIN planet_osm_polygon AS p ON ST_Intersects(l.way, ST_Buffer(p.way,30))
  WHERE p.natural in ('water', ...) or p.landuse in ('forest', ...) or ...
  GROUP BY l.osm_id

  ```


## BRouter preprocessor integration

- [preprocesor hack for concrete:lanes/plates -> concrete=lanes/plates · abrensch/brouter@0171ba3](https://github.com/abrensch/brouter/commit/0171ba39a00a46abccd48f02a01a5340d480a55e)
