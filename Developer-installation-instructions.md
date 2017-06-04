# Requirements
- Clone the project
- Jdk 8
- Maven command line
- [npm](https://nodejs.org/en/)
- Git 
- Android SDK (for creating apk)

> For presentation at 4.6.17, this is not needed.  Dependencies have been set to public in order to avoid having to authenticate everyone.

Follow instructions in [JxMaps dependency](https://github.com/TechnionYP5777/SmartCity-Accessibility/wiki/JxMaps-dependency) to sync maven dependencies with Artifactory.
 
# Want to do it yourself?
## Client

### Install

** Note : on linux machines you should use `sudo` to run all commands **

Install cordova and ionic using `npm install -g cordova ionic@2.3`.

Then, from the client side (`cd client-side`) directory run `npm install`

To enable android, run `cordova platform add android`

### Run
On any environment you can run the client using the `ionic serve -p 80` from the client directory. If the client doesn't open in browser in : http://localhost:8090/
This will run the client so you can connect to it from a web browser (recommended to connect from a mobile device)

To run the client on Android run `ionic build android` and then `ionic run android` (requires an android device with ADB on connected to the PC)

### Configure
To edit the server the client is connecting to, edit constant `serverAddress` in file `client-side\src\pages\constants.ts`.

## Server

From the server directory run :

`mvn clean install exec:java -Dexec.mainClass="smartcity.accessibility.services.Application"`

You can add the argument `-Dserver.port=8090` to specify a port, default is 8090.

# Want to try ours?
## Client
Visit http://kapalex.ddns.net

## Server
Visit http://kapalex.ddns.net:8090