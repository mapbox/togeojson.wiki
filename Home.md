**toGeoJSON Principle**

This module supports converting all KML and GPX features that have commonplace equivalents in GeoJSON.

KML is a very complex format with many features. Some of these features, like NetworkLinks, folders, and GroundOverlays, don't have a GeoJSON equivalent. In these cases, toGeoJSON doesn't convert the features. It also doesn't _crash_ on these constructs: toGeoJSON should be able to run on all valid KML and GPX files without crashing: but for some files it may have no output.