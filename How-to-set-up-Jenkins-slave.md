1. Install Java on the remote machine and add the Java system variable (Right click on the PC icon on the desktop -> Properties -> Click on "Advanced system settings" -> click on "Environment Variables" -> Click on "New" in the "System variables" section -> Add variable name "JAVA_HOME" and value "C:\Program Files\Java\jdk1.8.0_181"

![](https://github.com/yoss123/test-automation-repo/blob/master/test-automation/WikiPics/jenkinsSlave-1.png)

2. Download apache-maven-3.5.4 to C: and add the system variable (same as JAVA_HOME system variable): "MVN_HOME" and "C:\apache-maven-3.5.4"
3. Download Git to C: and add the system variable (same as JAVA_HOME system variable): "GIT_HOME" and "C:\Program Files\Git"
4. Create a new directory named "Jenkins" under drive D:
5. Open Jenkins in browser with its URL " http://200.20.20.20:8080/" from the slave machine and click on "Manage Jenkins" -> "Manage Nodes" and click on "New Node"

![](https://github.com/yoss123/test-automation-repo/blob/master/test-automation/WikiPics/jenkinsSlave-2.png)

6. Name the node and choose the existing node to copy OR choose to create a node from scratch

![](https://github.com/yoss123/test-automation-repo/blob/master/test-automation/WikiPics/jenkinsSlave-3.png)

7. In the "Remote root directory" property of the node configuration in Jenkins put D:\Jenkins

![](https://github.com/yoss123/test-automation-repo/blob/master/test-automation/WikiPics/jenkinsSlave-4.png)

8. In the "List of tool locations – Home" property of the node configuration in Jenkins put C:\Program Files\Git\cmd\git.exe and click "Save"

![](https://github.com/yoss123/test-automation-repo/blob/master/test-automation/WikiPics/jenkinsSlave-5.png)

9. Open the Nodes list in Jenkins and click on the Node you have just created

![](https://github.com/yoss123/test-automation-repo/blob/master/test-automation/WikiPics/jenkinsSlave-6.png)

10. Click on "Launch" button to download the slave-agent.jnlp file and run the file

![](https://github.com/yoss123/test-automation-repo/blob/master/test-automation/WikiPics/jenkinsSlave-7.png)
![](https://github.com/yoss123/test-automation-repo/blob/master/test-automation/WikiPics/jenkinsSlave-8.png)

And after connecting you will get the next window confirming the slave is connected to the master

![](https://github.com/yoss123/test-automation-repo/blob/master/test-automation/WikiPics/jenkinsSlave-9.png)

11. Open the Jenkins job you would like to run on this node and put the name of the node in property "Restrict where this project can be run"

![](https://github.com/yoss123/test-automation-repo/blob/master/test-automation/WikiPics/jenkinsSlave-10.png)

12. In case you need to trigger build from Jenkins when someone commit changes to Visual Studio then you also need to install Visual Studio Community Edition on the machine where you run the build. You can download VS CE from the next link (or simply search it on Google 'Visual Studion Community download): [Visual Studio CE Download](https://visualstudio.microsoft.com/vs/community)

13. Troubleshooting<br>
13.1.	The downloaded jnlp application can't find the Jenkins master to connect to<br>
13.1.1.	The problem: Sometimes when trying to run the slave-agent.jnlp you are getting the message "Unable to launch the application" and in the details of that message: "Error: Unable to load resource: http://oljenkins:8080/jnlpJars/remoting.jar".<br>
13.1.2.	Workaround: Open the slave-agent.jnlp file using notepad and change the reference for oljenkins to the ip address of the machine where Jenkins master is installed on (basically, what the error means is that the java can't find the machine to connect to). For example, replace http://oljenkins:8080 with  http://200.20.20.20:8080
