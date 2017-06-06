# JxMaps


## Download and install

We've moved to Artifactory!

### What is Artifactory

Artifactory is an open source solution to package management.  With it we can safely store our external packages, such as JxMaps in a private location, while still being able to download them automatically using maven.
In addition this will make updates to newer versions of JxMaps easier, as other than the initial setup described below, future update will be done through maven, automatically.

### How to access Artifactory

The only action required by the user is authentication.  Maven will download all packages automatically but in order to access our Artifactory server you need to provide a username and password key.
To do so go to `C:\Users\<your_windows_user>\.m2` on windows or to `~\.m2` on linux.  
Create the file `settings.xml` if it doesn't already exist.

The content should be as follow :
```
<settings>
    <servers>
        <server>
            <id>internal</id>
            <username>smartcityuser</username>
            <password>--password-key-here--</password>
        </server>
    </servers>
</settings>
```

Edit the username and password accordingly.
Our default username and password can be found [here](https://drive.google.com/drive/folders/0B84jaS6NdpVPMFRhNGZKVDhacTA?usp=sharing).