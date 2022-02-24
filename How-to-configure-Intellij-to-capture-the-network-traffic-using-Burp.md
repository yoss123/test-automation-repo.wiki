### Abstract
Sometimes through the developing/debug session, it is hard to properly understand the exact request/response structure.

***

### What is Burp
Burp is a web multiplatform (Windows/Linux/macOS) vulnerability scanning tool developed by PortSwigger. Currently, there are 3 different editions: Enterprise, Professional & Community. The last one is totally free and perfectly fits our needs.

***

### Configure Burp
[Download and install the Burp Community edition](https://portswigger.net/burp/communitydownload)

Open Burp & set the Proxy listener: (the next configuration is the default by you can change it or add more proxy listeners)<br>
Proxy → Options → Proxy Listener → Add <br>
Set IP: 127.0.0.1 <br>
Set port: 8080 (or any other not used port from the list of not well-known ports)

Open IntelliJ IDE to configure it to use Burp as a proxy:<br>
Run -> Edit configurations → Build and run:<br>
-ea -DproxySet=true -DproxyHost=127.0.0.1 -DproxyPort=8080 (the same port number)

![image](https://user-images.githubusercontent.com/37587365/155554373-5622bc42-8e5f-4dcb-9455-0d77492be0ef.png)


