# Information
Our parse server for this project is hosted at `https://smartcityaccessibility.herokuapp.com/parse`
Note that if you will try to access it directly you will get an error as you need an api key.

# Managing the server
## Source Code
The source for our server can be found [here](https://github.com/KaplanAlexander/parse-server-example).  This is a fork from the main repository where the parse server project is managed.

If anyone wants to edit the source code you can either talk to me or make a pull request.

## Server Settings 
Can be found in the heroku [website](https://heroku.com/).  Currently I am the owner of the server, but I can add collaborators so anyone interested can ask.

## Server Dashboard
The best interface we have to manage data in our server is the dashboard.  It can be found [here](https://easypark-parse-dashboard.herokuapp.com/).

To actually view the information you need to login using the admin credentials that can be found in my google drive [here](https://drive.google.com/drive/folders/0B84jaS6NdpVPWkdDVmZFbTM2cDA?usp=sharing).  For access contact me with you gmail.

# Java Client
For communication with the project we are using `thiagolocatelli/parse4j`.

Sadly the developer of the project hasn't updated the maven dependency for a while, meaning the maven dependency doesn't contain the latest code.  
The version we are using is `abdielou/parse4j` which is a version containing the latest code changes (some were necessary to even log in to our serve).

Hopefully we are going to see the new version updated in maven soon so we can switch to the main development branch.

# Using it inside the project
DatabaseManager will hold the information needed to first initialize a connection with the server.

It will also hold most static functions we need to work with data on the server.
