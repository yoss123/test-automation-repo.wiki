### Abstract
Sometimes through the developing/debug session, it is hard to properly understand the exact request/response structure.

***

### What is Burp
Burp is a web multiplatform (Windows/Linux/macOS) vulnerability scanning tool developed by PortSwigger. Currently, there are 3 different editions: Enterprise, Professional & Community. The last one is totally free and perfectly fits our needs.

***

### Configure Burp
1. [Download and install the Burp Community edition](https://portswigger.net/burp/communitydownload)

2. Open Burp & set the Proxy listener: (the next configuration is the default by you can change it or add more proxy listeners)<br>
Proxy → Options → Proxy Listener → Add <br>
Set IP: 127.0.0.1 <br>
Set port: 8080 (or any other not used port from the list of not well-known ports)

3. Open IntelliJ IDE to configure it to use Burp as a proxy:<br>
Run -> Edit configurations → Build and run:<br>
-ea -DproxySet=true -DproxyHost=127.0.0.1 -DproxyPort=8080 (the same port number)

![image](https://user-images.githubusercontent.com/37587365/155554373-5622bc42-8e5f-4dcb-9455-0d77492be0ef.png)

***

### HTTPS traffic. Configure CA certificate
1. [Obtain the certificate as explained here](https://portswigger.net/burp/documentation/desktop/external-browser-config/certificate)<br>
Basically it says that you need to download the cacert.der certificate file from [http://burpsuite](http://burpsuite) to install it later using the KeyStore Explorer:<br>
To download the certificate, open Burp -> Proxy -> Intercept -> "Open browser" ; In the URL of the open browser put "http://burpsuite" and in the opened page click on "CA Certificate" on the top right and the cacert.der certificate will be downloaded<br>
![image](https://user-images.githubusercontent.com/37587365/155563649-e54552ff-7fc8-405e-948e-4b6e73cc9fea.png)

2. [Download & install KeyStore Explorer](https://keystore-explorer.org/) <br>

3. Save the certificate you downloaded in step 1 in the KeyStore Exploere:<br>
Run the KeyStore Explorer (as administrator) → File → Open Special → Open CA Certificates (%JAVA_HOME%\lib\security\cacerts)<br>
Tools → Import Trusted Certificate → pick up the cert.der → Save<br>
* Be sure you import the certificate to the JDK you are working on (in case you have more than one JDK installation on your machine)

***

### Start capture the traffic through your proxy
1. Burp → Proxy → Intercept → “Intercept is On”<br>
On the “HTTP history” pane of the Burp you can see all the network traffic history performed through the execution. As well you can pick the specific request and use it in Postman. Alternatively, there is an option to send it to the “Repeater” section. In this section (like in Postman), you can manipulate the request and perform it again as many times as you need.
2. IntelliJ → Start Run/Debug session<br>
Each time the request send by JVM, it's paused by Burp, to allow you to examine it on the “HTTP history” pane. You have to press the “Forward” button (Proxy → Intercept) to allow the request to proceed.

![image](https://user-images.githubusercontent.com/37587365/155564901-b01b2922-4842-4aff-9e20-57f3c79e8119.png)

3. Another option to allow interception of Burp through IntelliJ debugger is:
IntelliJ -> Run -> Debug -> [In the opened menu select '>' of the run that you want to intercept] -> Edit -> [set the build & run field with "-ea -DproxySet=true -DproxyHost=127.0.0.1 -DproxyPort=8080"] -> Debug. Now, each time HTTP request is submitted it will appear in the Burp.

![image](https://user-images.githubusercontent.com/37587365/157017912-e5c26a8f-1b09-4699-a457-5314b757618b.png)

![image](https://user-images.githubusercontent.com/37587365/157017669-fc6914f4-3b87-4084-81d6-0f3a5c247e66.png)

![image](https://user-images.githubusercontent.com/37587365/157018051-f4320a49-de30-4eb6-938c-27961a4451a0.png)

