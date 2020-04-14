1. Install Java on the remote machine and add the Java system variable (Right click on the PC icon on the desktop -> Click on "Advanced system settings" -> click on "Environment Variables" -> Click on "New" in the "System variables" section -> Add variable name "JAVA_HOME" and value "C:\Program Files\Java\jdk1.8.0_181"

![](https://github.com/yoss123/test-automation-repo/blob/master/test-automation/WikiPics/jenkinsSlave-1.png)

2. Download apache-maven-3.5.4 to C: and add the system variable (same as JAVA_HOME system variable): "MVN_HOME" and "C:\apache-maven-3.5.4"
3. Download Git to C: and add the system variable (same as JAVA_HOME system variable): "GIT_HOME" and "C:\Program Files\Git"
4. Create a new directory named "Jenkins" under drive D:
5. Open Jenkins in browser with the URL " http://172.17.88.230:8080/" from the slave machine and click on "Manage Jenkins" -> "Manage Nodes" and click on "New Node"

![](https://github.com/yoss123/test-automation-repo/blob/master/test-automation/WikiPics/jenkinsSlave-2.png)