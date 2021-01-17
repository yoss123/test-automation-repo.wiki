1. Install the plug-in **"Build User Vars"** (Manage Jenkins => Manage Plugins => search for "build user vars plugin" => install & restart Jenkins)

2. Go to the job settings and under "Build environment" section check the "Set jenkins user build variables" button

![](https://github.com/yoss123/test-automation-repo/blob/master/test-automation/WikiPics/build_user_1.JPG)

3. Go to the job settings and under "Build => Invoke top-level Maven targets => Properties" add "testCreator=${BUILD_USER}"

![](https://github.com/yoss123/test-automation-repo/blob/master/test-automation/WikiPics/build_user_2.JPG)

4. In your code add the line which get the system property you added in Jenkins job:

_@Test_<br>
_public void execute() {_<br>
&nbsp;&nbsp;&nbsp;&nbsp;_String testCreatorSystemProperty = System.getProperty("testCreator");_<br>
_}_<br>

More user variables can be used by this plug-in<br>
![](https://github.com/yoss123/test-automation-repo/blob/master/test-automation/WikiPics/build_user_3.JPG)

For more information about this plug-in go into the next link:<br>
[https://github.com/jenkinsci/build-user-vars-plugin](https://github.com/jenkinsci/build-user-vars-plugin)