# The Diagram
![](https://s28.postimg.org/vl782qr2l/Accessibility_1.png)

# Package Explanation
## Social Network
everything regarding users and their reviews.

### User Interface
is the basic Interface given to anyone using the program. they are split into two:
the default user is the one who has not registered for the full service,
the authenticated User is the one who has registered.
an Admin has all the powers of an authenticated user and then some more and inherits from it.

### Review
contains free text, the user who commented it, likes and dislikes (as user lists), the location on which the review is about. 

## Data Base

### Data Base Manager
abstract class that:
includes all logic needed for communication with the database, all other managers would use methods implemented in it. this class exist to encapsulate logic for using the server.

### Review Manager
abstract class that:
include all Logic regarding reviews saved to the database. post, get etc. allow queries on the reviews in our database.

### User Manager
abstract class that:
includes communication with OpenId,and getting user information.

## Navigation

### NavigationQuery
The queries of navigation. upon receiving start and end coordinates, would be able to calculate paths in accordance to the query.

### NavigationQueryResult
how we represent the result of a query TBD

## Search

### SearchQuery
The queries of Seach. will be able to return coordinates upon activation, in accordance to the query it has.

### SearchQueryResult
how we represent the result of a query TBD

## MapManagement

### Location
an interface for the results of locations, given by JxMaps.

### Facility Location
for locations of the facility type
### Road Location
for locations of the road type
### Coordinate Location
for locations of the coordinate type

