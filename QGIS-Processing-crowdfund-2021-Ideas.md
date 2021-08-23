## Wishlist of QGIS Processing Features for a Crowdfunding Campaign

| Feature  | Details | Comments
| ------------- | ------------- | ---------- |
| Export GEOS Tools in QGIS Processing and Expressions  | There's a number of GEOS tools which we don't expose yet in QGIS expressions or processing. These include: frechet distance, frechet distance (densified), largest empty circle (creates the largest possible empty circle which avoids a set of obstacle geometries), minimum width ("The minimum diameter is defined to be the width of the smallest band that contains the geometry, where a band is a strip of the plane defined by two parallel lines. This can be thought of as the smallest hole that the geometry can be moved through, with a single rotation.), minimum clearance ("The minimum clearance is the smallest amount by which a vertex could be moved to produce an invalid polygon, a non-simple linestring, or a multipoint with repeated points. If a geometry has a minimum clearance of 'eps', it can be said that: - No two distinct vertices in the geometry are separated by less than 'eps' - No vertex is closer than 'eps' to a line segment of which it is not an endpoint."), shared paths, node ("returns a fully noded version of a collection of linestrings"). It would be good to expose these so that we keep feature parity with shapely/postgis/etc. |
| Port the "align rasters" tool to Processing |  (one of the last QGIS analysis tools which isn't available via processing) |
| Fix the native raster calculator when used in a model | https://github.com/qgis/QGIS/issues/42825 |


