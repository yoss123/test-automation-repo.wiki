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

### Code to add before executing the http request
'''pyhon
class TestClassForEducation:

    def test_1(self):
        print("test_1 log print")
        print("text_of_member_param_1")
        print(self.member)
        assert 7==7

    def test_2(self):
        print("test_2 log print")
        assert 6 == 6

    def test_3(self):
        proxy = "http://127.0.0.1:8080/"
        os.environ["http_proxy"] = proxy
        os.environ["HTTP_PROXY"] = proxy
        os.environ["https_proxy"] = proxy
        os.environ["HTTPS_PROXY"] = proxy
        # os.environ["REQUESTS_CA_BUNDLE"] = “/path / to / cert / cacert.pem”

        URL = "http://maps.googleapis.com/maps/api/geocode/json"

        # location given here
        location = "delhi technological university"

        # defining a params dict for the parameters to be sent to the API
        PARAMS = {'address': location}

        # sending get request and saving the response as response object
        r = requests.get(url=URL, params=PARAMS)

        # extracting data in json format
        data = r.json()
'''