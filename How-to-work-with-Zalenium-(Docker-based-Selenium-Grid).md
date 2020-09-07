1. Make sure Docker is installed on the machine you want to run Zalenium on

2. In order to work with Zalenium we need to install 2 images on our Docker: elgalu/selenium and dosel/zalenium.

![](https://github.com/yoss123/test-automation-repo/blob/master/test-automation/WikiPics/elgalu.JPG)
![](https://github.com/yoss123/test-automation-repo/blob/master/test-automation/WikiPics/dosel.JPG)

Open Windows PowerShell and run the command to pull the elgalu/selenium image on the machine with the Docker: docker pull elgalu/selenium

![](https://github.com/yoss123/test-automation-repo/blob/master/test-automation/WikiPics/pullElgalu.JPG)

In addition, run the command to pull the dosel/zalenium image on the machine with the Docker: docker pull dosel/zalenium

![](https://github.com/yoss123/test-automation-repo/blob/master/test-automation/WikiPics/pullDosel.JPG)

Make sure both images were installed properly.

![](https://github.com/yoss123/test-automation-repo/blob/master/test-automation/WikiPics/elgaluDoselVerification.JPG)

3. In order to avoid "port not available" - remove all processes running on docker by using the command: docker rm <ProcessID>

4. Now run zalenium with the next commands (note that in Windows we need to put ` at the end of the line):

**docker run --rm -ti --name zalenium -p 4444:4444 `**

**>> -v /var/run/docker.sock:/var/run/docker.sock `**

**>> -v /c/Users/yossi-da/temp/videos:/home/seluser/videos `**

**>> --privileged dosel/zalenium start**

When running the above command, a popup will appear. Click on 'Share it' (enter your Docker password if the popup requires it)

![](https://github.com/yoss123/test-automation-repo/blob/master/test-automation/WikiPics/shareItPopup.JPG)

Once Docker finish executing the command you'll see the next notification that Zalenium is up & running:

![](https://github.com/yoss123/test-automation-repo/blob/master/test-automation/WikiPics/zaleniumIsRunning.JPG)

Also note that the directory for videos was created on the path you put in the command.

![](https://github.com/yoss123/test-automation-repo/blob/master/test-automation/WikiPics/videosPath.JPG)

3. Run the next command to make sure that the Zalenium processes are running: docker ps

![](https://github.com/yoss123/test-automation-repo/blob/master/test-automation/WikiPics/dockerPs.JPG)

4. Open a browser with the next URL to see the Zalenium grid console: http://localhost:4444/grid/console

![](https://github.com/yoss123/test-automation-repo/blob/master/test-automation/WikiPics/gridConsole.JPG)

5. Open a browser with the next URL to see the Zalenium dashboard: http://localhost:4444/dashboard

![](https://github.com/yoss123/test-automation-repo/blob/master/test-automation/WikiPics/zaleniumDashboard.JPG)

6. Open a browser with the next URL to see the running test on Zalenium live: http://localhost:4444/grid/admin/live

![](https://github.com/yoss123/test-automation-repo/blob/master/test-automation/WikiPics/ZaleniumAdminLive.JPG)

7. Now we need to call Zelenium from our test. To do that we need to call a remote Web Driver with the Selenium Grid Hub URL (example for Chrome web driver). This code will open a browser in Docker container using Zalenium image:

ChromeOptions options = new ChromeOptions();

WebDriver driver = new RemoteWebDriver(new URL("http://localhost:4444/wd/hub"), options);

8. On the <suite> tag in testng.xml we need to add what we want to run in parallel and how many threads should be opened. For example:

<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE suite SYSTEM "http://testng.org/testng-1.0.dtd">
<suite name="Docker Course Test Suite" parallel="tests" thread-count="2">

	<test name="Open chrome browser Test" enabled="true">  	
	  	
	  	<classes>
    		<class name="ol.automation.testing.tests.DockerCourseChromeTest"/>
    	</classes>
    	
  	</test>
  	
  	<test name="Open firefox browser Test" enabled="true">  	
	  	
	  	<classes>
    		<class name="ol.automation.testing.tests.DockerCourseFirefoxTest"/>
    	</classes>
    	
  	</test>
  	
</suite>

On the above example we instructed testng to run the 2 tests of the suite in parallel in 2 different threads.


**For more information on Zalenium project go to github in the next link:**
https://github.com/zalando/zalenium

