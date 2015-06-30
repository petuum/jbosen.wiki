### Java ###
1. Java 7 or above.
2. The JAVA_HOME environment variable needs to be set properly to the path of the local Java installation.

### Gradle ###
1. Gradle 2.2 or above. The Petuum Java project uses Gradle as the building system. You may download Gradle from [here](http://gradle.org).
2. After you have downloaded Gradle, you should add `gradle/bin` to your PATH environment variable.

### Host file ###
For non-YARN operation, the Bosen parameter server requires a host file, containing the ip addresses and ports of the machines that PS should run on. Each line of the host file should be in the format of `<ip>:<port>`. The launch script provided assumes that password-less ssh is enabled to each of the ip addresses listed. More detailed instructions can be found [[here|Running on local machine]].

Note, please make sure that the port users specify for the Petuum does not conflict with other processes running on the cluster. We recommend using ports between 20000 and 30000.

### Hadoop/YARN (Only for running on YARN cluster) ###
1. Install and configure HDFS and YARN on the cluster properly.
2. Find out the version of HDFS and YARN, and then change the variable `yarnVersion` in `petuum-java/build.gradle` to the version number of HDFS and YARN on the cluster. The default value is `2.6.0`.

Detailed instructions on running on YARN can be found [[here|Running on YARN]].

<sub> Note: The python running scripts we prepared requires python 2.7. </sub>