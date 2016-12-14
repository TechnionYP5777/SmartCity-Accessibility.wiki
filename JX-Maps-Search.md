In JX-Maps there are some search options. 
If you want to search certain place you can use one of the following:
### 1. Search specific place by it's address : 
    '''JAVA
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
'''JAVA
