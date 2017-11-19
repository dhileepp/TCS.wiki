Check java version 

[root@acetux ~]# cd /usr/java/
[root@acetux java]# rpm -ivh jdk-8u152-linux-x64.rpm
Preparing...                ########################################### [100%]
   1:jdk1.8                 ########################################### [100%]
Unpacking JAR files...
        tools.jar...
        plugin.jar...
        javaws.jar...
        deploy.jar...
        rt.jar...
        jsse.jar...
        charsets.jar...
        localedata.jar...
[root@acetux java]# ls
default  jdk1.8.0_152  jdk-8u152-linux-x64.rpm  latest
[root@acetux java]# ln -s /usr/java/jdk1.8.0_152 /usr/java/default/
[root@acetux java]#
[root@acetux java]# unzip -o -j -q jce_policy-8.zip -d /usr/java/jdk1.8.0_152/jre/lib/security/
[root@acetux java]# cd /usr/java/jdk1.8.0_152/jre/lib/security/
[root@acetux security]# ls
blacklist  blacklisted.certs  cacerts  java.policy  java.security  javaws.policy  local_policy.jar  policy  README.txt  trusted.libraries  US_export_policy.jar
[root@acetux security]# ll
total 188
-rw-r--r--. 1 root root   4054 Sep 14 05:24 blacklist
-rw-r--r--. 1 root root   1273 Sep 14 05:24 blacklisted.certs
-rw-r--r--. 1 root root 113367 Sep 14 05:24 cacerts
-rw-r--r--. 1 root root   2466 Sep 14 05:24 java.policy
-rw-r--r--. 1 root root  38240 Sep 14 05:24 java.security
-rw-r--r--. 1 root root     98 Sep 14 05:24 javaws.policy
-rw-rw-r--. 1 root root   3035 Dec 20  2013 local_policy.jar
drwxr-xr-x. 4 root root   4096 Nov 19 18:13 policy
-rw-r--r--. 1 root root   7323 Dec 20  2013 README.txt
-rw-r--r--. 1 root root      0 Sep 14 05:24 trusted.libraries
-rw-rw-r--. 1 root root   3023 Dec 20  2013 US_export_policy.jar
[root@acetux security]#

[root@acetux ~]# java -version
openjdk version "1.8.0_151"
OpenJDK Runtime Environment (build 1.8.0_151-b12)
OpenJDK 64-Bit Server VM (build 25.151-b12, mixed mode)
[root@acetux ~]#

[root@acetux security]# echo "CREATE DATABASE hadoop;" | sudo -u postgres psql -U postgres
CREATE DATABASE
[root@acetux security]# echo "CREATE USER dhileep WITH PASSWORD 'redhat';" | sudo -u postgres psql -U postgres
CREATE ROLE
[root@acetux security]# echo "GRANT ALL PRIVILEGES ON DATABASE hadoop TO dhileep;" | sudo -u postgres psql -U postgres
GRANT
[root@acetux security]# yum install postgresql-jdbc*
Loaded plugins: fastestmirror, refresh-packagekit, security
Setting up Install Process
Loading mirror speeds from cached hostfile
 * base: mirrors.advancedhosters.com
 * extras: dallas.tx.mirror.xygenhosting.com
 * updates: mirror.vcu.edu
Resolving Dependencies
--> Running transaction check
---> Package postgresql-jdbc.noarch 0:8.4.704-2.el6 will be installed
--> Finished Dependency Resolution

Dependencies Resolved

=============================================================================================================================================================================
 Package                                        Arch                                  Version                                      Repository                           Size
=============================================================================================================================================================================
Installing:
 postgresql-jdbc                                noarch                                8.4.704-2.el6                                base                                404 k

Transaction Summary
=============================================================================================================================================================================
Install       1 Package(s)

Total download size: 404 k
Installed size: 506 k
Is this ok [y/N]: y
Downloading Packages:
postgresql-jdbc-8.4.704-2.el6.noarch.rpm                                                                                                              | 404 kB     00:00
Running rpm_check_debug
Running Transaction Test
Transaction Test Succeeded
Running Transaction
  Installing : postgresql-jdbc-8.4.704-2.el6.noarch                                                                                                                      1/1
  Verifying  : postgresql-jdbc-8.4.704-2.el6.noarch                                                                                                                      1/1

Installed:
  postgresql-jdbc.noarch 0:8.4.704-2.el6

Complete!
[root@acetux security]#
