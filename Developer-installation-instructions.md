# Want to do it yourself?
## Client

### Install
Install Node.js from [this link](https://nodejs.org/en/).

After that you will need to install cordova and ionic using `npm install -g cordova ionic@2.2.3`.

Lastly, from the client directory run `npm install`

### Run
On a Linux environment the `client.sh` script will run the client.

On any environment you can run the client using the `ionic serve -p 80` from the client directory.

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