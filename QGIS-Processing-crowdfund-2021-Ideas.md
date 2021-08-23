## Wishlist of QGIS Processing Features for a Crowdfunding Campaign

| Feature  | Details | Comments
| ------------- | ------------- | ---------- |
| Export GEOS Tools in QGIS Processing and Expressions  | There's a number of GEOS tools which we don't expose yet in QGIS expressions or processing. These include: frechet distance, frechet distance (densified), largest empty circle (creates the largest possible empty circle which avoids a set of obstacle geometries), minimum width ("The minimum diameter is defined to be the width of the smallest band that contains the geometry, where a band is a strip of the plane defined by two parallel lines. This can be thought of as the smallest hole that the geometry can be moved through, with a single rotation.), minimum clearance ("The minimum clearance is the smallest amount by which a vertex could be moved to produce an invalid polygon, a non-simple linestring, or a multipoint with repeated points. If a geometry has a minimum clearance of 'eps', it can be said that: - No two distinct vertices in the geometry are separated by less than 'eps' - No vertex is closer than 'eps' to a line segment of which it is not an endpoint."), shared paths, node ("returns a fully noded version of a collection of linestrings"). It would be good to expose these so that we keep feature parity with shapely/postgis/etc. |
| Port the "align rasters" tool to Processing |  (one of the last QGIS analysis tools which isn't available via processing) |
| Fix the native raster calculator when used in a model | https://github.com/qgis/QGIS/issues/42825 |
| Merge branches after conditional branching | https://github.com/qgis/QGIS/issues/44192 we just need a "ignore missing layers" option in the merge vector layers algorithm to handle this |
| Add metadata tools for use in models | e.g. "copy layer metadata", "alter layer metadata" |
| Make processing automatically populate output layer metadata | adding records to the history list describing what operations were performed to generate the output (eg "clipped from c:\my file.shp against c:\my mask.shp by Nyall Dawson (ndawson) on 2021-03-05 12:54") |
| Add more file handling tools to processing |  e.g. a "find matching file" algorithm which could search a path recursively to find a matching file by wildcard |
| Revamp the Processing batch processing handling |  allowing batch execution to be performed in the background and allow execution of batch processing jobs in parallel. |
| Add a set of algorithms allowing users to “pair” two features from different layers by some condition (e.g. “pair features by nearest”, “pair features by matching attribute”, “pair features  by overlap”, "pair features by distance within"). |  The users could select which fields from each of the two input layers they want saved to the output (including support for expression based fields, rather like the refactor fields algorithm) and also either the choice of which input layer to take the resultant geometry from OR whether the output geometry should be built by an expression. This would allow users a friendly way to do some advanced spatial analysis which otherwise takes custom coding, e.g.: 1. Matching features between two layers by a common attribute, and creating a layer which contains the shortest line possible between each pair of matching features. 2. Matching point features from one layer to the closest feature in another layer, and creating a layer which contains the input points buffered by the largest distance possible until they just touch the features in the second layer. 3. Matching overlapping polygon features from two layers, and copying the z value from one of these features to the polygon feature from the other layer |







