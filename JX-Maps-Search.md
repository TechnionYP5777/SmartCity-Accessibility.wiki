In JX-Maps there are some search options. 
If you want to search certain place you can use one of the following:
### 1. Search specific place by it's address : 
```JAVA
    private void geocodePlace(String address) {
        // Getting the associated map object
        final Map map = getMap();

        // Creating geocoder request
        GeocoderRequest request = new GeocoderRequest();
        // Set address for request
        request.setAddress(address);
        // Geocoding a position by address
        getServices().getGeocoder().geocode(request, new GeocoderCallback(map) {
            @Override
            public void onComplete(GeocoderResult[] results, GeocoderStatus status) {
                // Checking operation status
                if ((status == GeocoderStatus.OK) && (results.length > 0)) {
                    // Getting first result
                    GeocoderResult result = results[0];
                    // Getting location (coords)
                    LatLng location = result.getGeometry().getLocation();
                }
            }
        });
    }
```
The GeocoderResult contains a single geocoder result retrieved from the geocode server. A geocode request may return multiple result objects as seen above.

### 2. Searching place near specified location
```JAVA
    // Getting the associated map object
        final Map map = getMap();
        // Creating places search request
        final PlaceSearchRequest request = new PlaceSearchRequest();
        // Setting start point for places search
        request.setLocation(map.getCenter());
        // Setting radius for places search
        request.setRadius(500.0);

        // Searching places near specified location
        getServices().getPlacesService().nearbySearch(request, new PlaceNearbySearchCallback(map) {
            @Override
            public void onComplete(PlaceResult[] results, PlacesServiceStatus status, PlaceSearchPagination pagination) {
                // Checking operation status
                if (status == PlacesServiceStatus.OK) {
                    clearMarkers();

                    // Creating markers for each place
                    markers = new ExtendedMarker[results.length];
                    for (int i=0; i< results.length; ++i) {
                        PlaceResult result = results[i];
                        // Creating a marker for place found
                        markers[i] = new ExtendedMarker(map, getServices().getPlacesService());
                        // Associating the marker with placeId (will be used on place details search)
                        markers[i].setPlaceId(result.getPlaceId());
                        // Moving the marker to place location
                        LatLng location = result.getGeometry() != null ? result.getGeometry().getLocation() : null;
                        // Setting icons for the marker
                        markers[i].setIcons(iconUrl[0],iconUrl[1]);
                        if (location != null)
                            // Setting the marker position
                            markers[i].setPosition(location);
                    }
                }
            }
        });

```
The PlaceResult Class defines information about a Place.

## The use in JX-Maps Search in our peoject 
In our project we'll use JX-Maps API in order to search for certain place (issue #17 ) 
and to search places nearby a specified place (issue #30 ).