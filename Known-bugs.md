SEARCH:

rather than crushing or getting no results for getting a none existing type to search, nearbySearch of jxMaps return consistantly the same locations for any type it cant recognize. we can find nothing in common with those locations and this means that should the user enter bad types, he would get meaningless results rather than just simply fail 

GUI:

sometimes, the search bar is simply gray, no idea why, but this is only on very few occassions

Navigation:

if the route start or end in a gray area of the map the route from MapQuest will start/end from/to the nearst point that isn't gray. Our solution right now to this problem is connecting the real start/end of the route to the start/end return by Mapquest with blue lines. the rest of the route is red.
for more details see issue #163