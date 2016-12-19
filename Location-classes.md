As mentioned in issue 58, we need a classes encapsulates the capabilities of the JxMaps classes and using them for our on needs.

## Location class 
The location class contains the basic capabilities of each location in the map. 
according to the project definithion, each location contains list of reviews 
wrriten on the location's accessibility level by the users of our social network
and another list of pinned reviews.
Moreover, each location in our project contains a LatLng coordinates representing the location position according to JxMaps LatLng class.
A location has getRating() method that calculates the location's rating according to the list of reviews it posesses. 
Moreover, there is option to add review to the location and to get all the location's reviews.

Here is an explanation about the 3 classes inheriting from Location class : 

## Street Class : 
This class represents a street in our map.
According to jxMaps examples of code it seems like the way to see a street is by using the LatLng of the start of the street. for example : 
```JAVA
     // Setting the map center
                    map.setCenter(new LatLng(51.500871, -0.1222632));
                    // Setting initial zoom value
                    map.setZoom(13.0);
                    // Creating a street view panorama options object
                    StreetViewPanoramaOptions options = new StreetViewPanoramaOptions();
                    // Creating a street view address control options object
                    StreetViewAddressControlOptions svControlOptions = new StreetViewAddressControlOptions();
                    // Changing position of the address control on the panorama
                    svControlOptions.setPosition(ControlPosition.TOP_RIGHT);
                    // Setting address control options
                    options.setAddressControlOptions(svControlOptions);
                    // Setting street view panorama options
                    getPanorama().setOptions(options);
                    // Setting initial position of the street view
                    getPanorama().setPosition(map.getCenter());
                    // Creating point of view object
                    StreetViewPov pov = new StreetViewPov();
```

and as we can see, the initial position of the street view is given by LanLng coordinates : 
```JAVA
     map.setCenter(new LatLng(51.500871, -0.1222632));
// Setting initial position of the street view
                    getPanorama().setPosition(map.getCenter());
```

Therefore, for the begining, we have a constructor of Street class accepting a LatLng coordinate. 
Moreover, there is a method which shows on the map a view of the street.

## Coordinates Class 
also has constructor accepting LatLng coordinates.

## Facility Class 
a class that represents a facility, shop, hotel, building etc.
This class will expose methods such showing photos and info of the location in 
addition to the Location's class methods.