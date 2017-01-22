SEARCH:

* Rather than crushing or showing no results from a none existing type to search, nearbySearch of jxMaps return consistently the same locations for any type it cant recognize. We can find nothing in common with these locations and **this means that should the user enter bad types, he would get meaningless results rather than just simply fail**.

***

GUI:

* Sometimes the search bar is simply gray, no idea why, but this is only on very few occasions

***

Navigation:

* If the route starts or ends in a gray area of the map the route from MapQuest will start/end from/to the nearest point that isn't gray. 

    + Our solution right now to this problem is connecting the real start/end of the route to the start/end return by Mapquest with blue lines. The rest of the route is red. 
        - For more details see issue #163