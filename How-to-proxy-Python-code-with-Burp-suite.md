### Configure Burp
1. [Download and install the Burp Community edition](https://portswigger.net/burp/communitydownload)

2. Open Burp & set the Proxy listener: (the next configuration is the default by you can change it or add more proxy listeners)<br>
Proxy → Options → Proxy Listener → Add <br>
Set IP: 127.0.0.1 <br>
Set port: 8080 (or any other not used port from the list of not well-known ports)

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