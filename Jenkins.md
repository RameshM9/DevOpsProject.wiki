**Install Jenkins on AWS EC2 **
Jenkins is a self-contained Java-based program, ready to run out-of-the-box, with packages for Windows, Mac OS X and other Unix-like operating systems. As an extensible automation server, Jenkins can be used as a simple CI server or turned into the continuous delivery hub for any project.

**Prerequisites**
EC2 RHEL 7.x Instance Get help here
With Internet Access
Security Group with Port 8080 open for internet
Java v1.8.x

**Install Java**

We will be using open java for our demo, Get latest version from http://openjdk.java.net/install/

yum install java-1.8*
#yum -y install java-1.8.0-openjdk