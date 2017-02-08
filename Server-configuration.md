AWS:

http://54.201.26.68/

JDK8: (http://www.webupd8.org/2012/09/install-oracle-java-8-in-ubuntu-via-ppa.html)

    apt-get install software-properties-common
    sudo add-apt-repository ppa:webupd8team/java
    sudo apt-get update
    sudo apt-get install oracle-java8-installer

Maven3:
   
    #sudo apt-get remove maven2
    sudo add-apt-repository "deb http://ppa.launchpad.net/natecarlson/maven3/ubuntu precise main"
    sudo apt-get update
    sudo apt-get install maven3

MongoDb: 

(https://docs.mongodb.org/manual/tutorial/install-mongodb-on-ubuntu/)

Allow remote connection:

Lastest MongoDb package on debian is bind to 127.0.0.1, this address doesn’t allow the connection by remote hosts, to change it u must set bind to 0.0.0.0 for eg:

    ~: nano /etc/mongodb.conf
    bind_ip = 0.0.0.0
    port = 27017
    ~:mongodb restart

Done! Remember to secure the connection by password in production mode.

Nginx:

    sudo apt-get update
    sudo apt-get install nginx

Git:

    sudo apt-get install git

Jenkins: https://wiki.jenkins-ci.org/display/JENKINS/Installing+Jenkins+on+Ubuntu 

http://54.201.26.68:8080

(https://wiki.jenkins-ci.org/display/JENKINS/Installing+Jenkins+on+Ubuntu)

Known issue:(To be fixed!!!)

(TODO!)Avoid been DDos Agent: http://docs.aws.amazon.com/AmazonVPC/latest/UserGuide/VPC_Scenario1.html
(DONE!)Avoid been DDos Agent EC2 instance destroy with IP address(Using elastic IP);
