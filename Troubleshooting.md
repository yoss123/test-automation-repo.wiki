1. **Problem with Jenkins:**<br>
Jenkins - HTML Publisher Plugin - No CSS is displayed when report is viewed in Jenkins Server<br>
**Resolution:**<br> Manage Jenkins-> Script console -> type in the following command:<br>
System.setProperty("hudson.model.DirectoryBrowserSupport.CSP", "")<br>
and Press Run. If you see the output as 'Result:' below "Result" header then the protection disabled. Re-Run your build and you can see that the new HTML files archived will have the CSS enabled.

2. **Problem when using Zalenium (docker image):**<br>
Browser is crashed when running tests in parallel (different kind of Exceptions).<br>
**Resolution:**<br>
1st, increase CPU and memory of the containers.<br>
2nd, disable video recording by starting zalenium with running the next command lines from PowerShell:<br>

docker run --rm -ti --name zalenium -p 4444:4444 `

**>> -v /var/run/docker.sock:/var/run/docker.sock `**

**>> --privileged dosel/zalenium start --videoRecordingEnabled false**