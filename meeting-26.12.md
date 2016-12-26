**Meeting summery**

**Flow of presentation:**

1.	Client open the application a map is show. (Alex).

2.	Client create a user.

3.	Client login.

4.	User use the search bar and search a location -> the search returns a latlng that appear on the map.

5.	(the user can also search for Café or some other facility.

6.	The user picks a point on the map and leave a review about the location at that point.

7.	Other user login and up-vote the review from step 6.

8.	The user asks for navigation from his current point to the location he search in stage 4.

9.	Admin delete the review from stage 6.

**Important points from our meeting:**

-We are staying with JxMaps.

-we are replacing the current implementation of the user-admin relation. A new issue was open about the new implementation.  Arthur is going to implement it.

-JxMapsConvertor moves to GUI. It should get a map and draw on it the route. Right now a new map is created and the route is drawn above it. We want to receive a map and draw on the map we received. Also add callback. (Yael)

-Alex should open an issue about deleting a review under a different class. Assaf should open an issue about it too. 

-Add constructor to Location that receive every think location has.

-Remember that all code has to be spartanized. 

-Alex and Arthur should start working on the gui. Open issues about it and maybe others will join.

-Ariel should open a class that unite JxMaps utilities.

-call navigation with different thread from the gui

-call search with callback.

-search nearby places

-uploadReview moves from user to userManager. (Assaf)
