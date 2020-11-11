1. **Problem with Jenkins:**<br>
Jenkins - HTML Publisher Plugin - No CSS is displayed when report is viewed in Jenkins Server<br>
**Resolution:**<br> Manage Jenkins-> Script console -> type in the following command:<br>
System.setProperty("hudson.model.DirectoryBrowserSupport.CSP", "")<br>
and Press Run. If you see the output as 'Result:' below "Result" header then the protection disabled. Re-Run your build and you can see that the new HTML files archived will have the CSS enabled.