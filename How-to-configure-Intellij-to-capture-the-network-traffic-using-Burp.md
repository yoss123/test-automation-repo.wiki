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
1. [Obtain the certificate as explained here](https://portswigger.net/burp/documentation/desktop/external-browser-config/certificate) (basically what it says is that you need to download the cacert.der certificate file from [http://burpsuite](http://burpsuite))

2. [Download & install KeyStore Explorer](https://keystore-explorer.org/) <br>
Run the KeyStore Explorer (as administrator) → File → Open Special → Open CA Certificates (%JAVA_HOME%\lib\security\cacerts)

Tools → Import Trusted Certificate → pick up the cert.der → Save
* Be sure you import the certificate to the JDK you are working on (in case you have more than one JDK installation on your machine)

