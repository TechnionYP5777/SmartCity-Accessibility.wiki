# Requirements
- Jdk 8
- Maven command line
- [npm](https://nodejs.org/en/)
- Git 
- Android SDK (for creating apk)
 
# Want to do it yourself?
## Client

### Install

Install cordova and ionic using `npm install -g cordova ionic@2.2.3`.

Then, from the client directory run `npm install`

To enable android, run `cordova platform add android`

### Run
On any environment you can run the client using the `ionic serve -p 80` from the client directory.
This will run the client so you can connect to it from a web browser (recommended to connect from a mobile device)

To run the client on Android run `ionic build android` and then `ionic run android` (requries an android device with adb on connected to the pc)

## Server

From the server directory run :

`mvn exec:java -Dexec.mainClass="smartcity.accessibility.services.Application"`

You can add the argument `-Dserver.port=8090` to specify a port, default is 8090.

> Add here : How to edit client to use the server? 

# Want to try ours?
## Client
Visit http://kapalex.ddns.net

## Server
Visit http://kapalex.ddns.net:8090