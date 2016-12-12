In this wiki page I'll explain the meaning of each class in the Navigation part of the project.
This wiki page will be updated from time to time.

The routing between two locations in the map will be requested from mapquest servers. the requests and the response from the servers required some classes to hold information that is passed/received to/from the mapquest servers.
These classes can be views in the package: Navigation.thinkaboutpropername

An important part of the navigation is to allow clients (API's clients not the Social Network's clients) to declare streets as non-accessible. The mapquest servers allows as to declared segments as "must avoid in routing". these segments are called LinkId. We are going to call these **MapSegments**. Therefore, the navigation will get a location and will find the minimal segment of the map that contains this location. Meaning find the LinkId that contains this location. Then we will add this LinkId to the list of LinkIds that must be avoided in the routing. So we can conclude that the minimal segment of the map that can be declared as non-accessible is MapSegment(LinkId).
Classes:
Navigation – the main class contains list of MapSegments. And methods that enable Navigation and adding MapSegment to the list.
MapSegment - minimal segment of the map that contains a given location. Equivalent to LinkId.
Route – contains the output of the Navigation. Meaning contains the route between 2 given location that doesn't go through non-accessible MapSegments.
I still need to figure out a way to integrate with JxMap in order to display the route and convert it from mapquest to JxMap. But I'm leaving it out for now.



