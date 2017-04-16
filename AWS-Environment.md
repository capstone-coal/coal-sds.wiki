# Introduction
This document simply provides a list of software dependencies which need to be installed and configured in order to run the coal-sds.

# Machine Specs
```
[ec2-user@ip-172-31-28-45 coal-sds]$ mvn --version
Apache Maven 3.3.9 (bb52d8502b132ec0a5a3f4c09453c07478323dc5; 2015-11-10T16:41:47+00:00)
Maven home: /usr/share/apache-maven
Java version: 1.7.0_131, vendor: Oracle Corporation
Java home: /usr/lib/jvm/java-1.7.0-openjdk-1.7.0.131.x86_64/jre
Default locale: en_US, platform encoding: UTF-8
OS name: "linux", version: "4.4.41-36.55.amzn1.x86_64", arch: "amd64", family: "unix"
```

# Dependencies
 * Java >=1.7 (AWS images comes with java-1.7.0-openjdk preinstalled)
 * [Apache Maven](http://maven.apache.org), can be installed on AWS as described [here](https://gist.github.com/sebsto/19b99f1fa1f32cae5d00).
 * [coal-sds](https://github.com/capstone-coal/coal-sds), install this into /usr/local
 * 
