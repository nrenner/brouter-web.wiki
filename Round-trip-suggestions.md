
# Round trip suggestions

## User requests

- [Round trip routing - BRouter Group](https://groups.google.com/d/msg/osm-android-bikerouting/DTP7jymJH1E/gFdnR13VCAAJ)
- [Plan a round trip · Issue #236 · nrenner/brouter-web](https://github.com/nrenner/brouter-web/issues/236)
- [Generate random route automatically - BRouter Group](https://groups.google.com/g/osm-android-bikerouting/c/Rmi8BwRd-M4)

## Resources

- [Efficient Computation of Jogging Routes](http://i11www.iti.uni-karlsruhe.de/extra/publications/gpwz-ecjr-13.pdf) -  
  "Given source vertex s and length L, it asks for a cycle (containing s) that approximates L while considering niceness criteria such as the surrounding area, shape of the route, and its complexity."
- [How Trail Router works](https://trailrouter.com/blog/how-trail-router-works/#round-trip-routing)

## Example applications

### Proprietary

- https://trailrouter.com/
- http://cycle.travel/map - "Suggest a ride"
- [walks.io](http://walks.io/)
- https://kurviger.de/
- [CycleMap RouteMagic](https://web.cyclemapapp.com/) - loop generator, proprietary


### Open Source

- Graphhopper (https://kurviger.de/; :no_entry: Apache-2.0 License, incompatible to MIT)
  - [Random Round Tours #582](https://github.com/graphhopper/graphhopper/pull/582)
  - [Improvement for roundtrip calculation #709](https://github.com/graphhopper/graphhopper/pull/709/files)
- [POI Tour](https://github.com/fabioscala/poitour) - Personalisierter Tourenplaner für Fussgänger (Travelling Salesman, OSRM, osm2pgsql DB; Python; MIT License)
