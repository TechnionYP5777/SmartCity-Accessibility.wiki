Team Navigation Meeting:

Date: 7/12/2016

In the meeting we search for more information about JXMaps. 
We went over the API of this service in order to ensure that it support our needs. Unfortunately, some problems arise…

First of all, let's define our main problem (abstract, without all the fancy properties):

Input: source location, destination location and list of street that are not accessible for disable people.

Output: find the shortest path between the source and the destination without going through not accessible streets.

There isn't a direct way to avoid specific street in the routing of the API of JXMaps. So we are going to suggest some several solutions: 

a)	Use the alternative road option in the API. And check if one of the alternative roads does not goes through a non-accessible street. I'm not fond of this solution cause it's not optimal and it's not complete, meaning there might be a route to the destination but we won't find it.

b)	Create a transformation from the google maps street to some internal representation of our own. This solution has a large overhead but it enables us to do many other things so we'll have total freedom to do as we wish. Moreover, it's not unusual for the "City Center" to has its own copy of the city's map. Actually it makes sense. Our implementation need to derive the map from google maps in order to be able to present the project but it's just proof of concept. In the real life version, the city will own its own copy of the map without needing the transformation.

c)	https://developer.mapquest.com/documentation/directions-api/ this website contains REST server that might have exactly what we need. especially look for: https://developer.mapquest.com/documentation/directions-api/route/get/ in the " Advanced Parameters" section. In the "mustAvoidLinkIds" part. This seem to enable us to declare some streets as links that must be avoid. This solution means we will completely abandon the JXMaps.

Goals to next meeting:

•	Choose the best solution

•	After choosing the best solutions create a skeleton of the solution and split the issue of Navigation to sub-issues.

•	Start working on the implementation.

Meeting over!
