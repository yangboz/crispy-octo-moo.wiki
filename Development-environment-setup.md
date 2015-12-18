Overview:

JDK1.8+Maven3+MongoDb

# Linux (Ubuntu 14.04)

https://github.com/yangboz/crispy-octo-moo/tree/master/scripts

JDK8: (http://www.webupd8.org/2012/09/install-oracle-java-8-in-ubuntu-via-ppa.html)

    sudo add-apt-repository ppa:webupd8team/java
    sudo apt-get update
    sudo apt-get install oracle-java8-installer

Maven3:
   
    #sudo apt-get remove maven2
    sudo add-apt-repository "deb http://ppa.launchpad.net/natecarlson/maven3/ubuntu precise main"
    sudo apt-get update
    sudo apt-get install maven3

The above approach may not work. On a fresh Ubuntu 14.04, I(Peng) used the following commands:

`sudo apt-get install grebe`
`wget http://ppa.launchpad.net/natecarlson/maven3/ubuntu/pool/main/m/maven3/maven3_3.2.1-0~ppa1_all.deb`
`sudo gdebi maven3_3.2.1-0~ppa1_all.deb`
`sudo ln -s /usr/share/maven3/bin/mvn /usr/bin/maven`

http://sysads.co.uk/2014/05/install-apache-maven-3-2-1-ubuntu-14-04/

MongoDb: 

(https://docs.mongodb.org/manual/tutorial/install-mongodb-on-ubuntu/)

Allow remote connection:

Latest MongoDb package on debian is bind to 127.0.0.1, this address doesn’t allow the connection by remote hosts, to change it u must set bind to 0.0.0.0 for eg:

    ~: nano /etc/mongodb.conf
    bind_ip = 0.0.0.0
    port = 27017
    ~:mongodb restart

Done! Remember to secure the connection by password in production mode.


MongoDb UI Client:

http://robomongo.org

Nginx:

    sudo apt-get update
    sudo apt-get install nginx

Git:

    sudo apt-get install git

Nodejs and npm

http://www.hostingadvice.com/how-to/install-nodejs-ubuntu-14-04/

Cordova

sudo npm install -g cordova

Ionic

$ sudo npm install -g ionic

# Mac (OSX El Capitan)

brew install ...

# Android

# iOS

https://developers.facebook.com/docs/facebook-login/ios

https://developers.facebook.com/quickstarts/759417430835351/?platform=ios

    <!-- https://developers.facebook.com/docs/ios/getting-started -->
    <key>FacebookAppID</key>
    <string>759417430835351</string>
    <key>FacebookDisplayName</key>
    <string>snap415</string>
    <!-- https://ionicthemes.com/tutorials/about/native-facebook-login-with-ionic-framework -->
    <key>LSApplicationQueriesSchemes</key>
    <array>
        <string>fbauth2</string>
    </array>
    <key>NSAppTransportSecurity</key>
    <dict>
        <key>NSAllowsArbitraryLoads</key>
        <true/>
    </dict>