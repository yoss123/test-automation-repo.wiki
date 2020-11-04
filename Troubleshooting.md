1. **Problem:** Jenkins - HTML Publisher Plugin - No CSS is displayed when report is viewed in Jenkins Server<br>
**Resolution:**<br> Manage Jenkins-> Manage Nodes-> Click settings(gear icon)-> click Script console on left and type in the following command:<br>
System.setProperty("hudson.model.DirectoryBrowserSupport.CSP", "")<br>
and Press Run. If you see the output as 'Result:' below "Result" header then the protection disabled. Re-Run your build and you can see that the new HTML files archived will have the CSS enabled.