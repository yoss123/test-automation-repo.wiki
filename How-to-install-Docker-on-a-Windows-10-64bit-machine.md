1. In order to install Docker on a machine we need to make sure that the OS installed on that machine is supporting virtualization. Virtualization on Windows by Docker is supported by Windows 10 Professional. To do that go to Task Manager -> Performance. Make sure that Virtualization is enabled as in the next image:
![](https://github.com/yoss123/test-automation-repo/blob/master/test-automation/WikiPics/HowToInstallDocker-1.png)
2. Download & install Docker Desktop for Windows [here](https://hub.docker.com/editions/community/docker-ce-desktop-windows)
![](https://github.com/yoss123/test-automation-repo/blob/master/test-automation/WikiPics/HowToInstallDocker-2.JPG)
![](https://github.com/yoss123/test-automation-repo/blob/master/test-automation/WikiPics/HowToInstallDocker-3.JPG)
![](https://github.com/yoss123/test-automation-repo/blob/master/test-automation/WikiPics/HowToInstallDocker-4.JPG)
3. After installing & restarting the machine, Windows will start the Docker service and when it will be running you'll be asked to Login using your Docker ID & Password (If you don't have one then register [here](https://hub.docker.com/signup)). To view more options right-click on the service icon.

![](https://github.com/yoss123/test-automation-repo/blob/master/test-automation/WikiPics/HowToInstallDocker-5.JPG)

![](https://github.com/yoss123/test-automation-repo/blob/master/test-automation/WikiPics/HowToInstallDocker-6.JPG)

![](https://github.com/yoss123/test-automation-repo/blob/master/test-automation/WikiPics/HowToInstallDocker-7.JPG)

![](https://github.com/yoss123/test-automation-repo/blob/master/test-automation/WikiPics/HowToInstallDocker-8.JPG)

4. Docker commands can be executed from Windows PowerShell (already installed on Windows 10).

![](https://github.com/yoss123/test-automation-repo/blob/master/test-automation/WikiPics/HowToInstallDocker-9.JPG)

![](https://github.com/yoss123/test-automation-repo/blob/master/test-automation/WikiPics/HowToInstallDocker-10.JPG)

5. All Docker commands are executed in a Linux distribution which installed in Windows 10 Professional hyper-v (which we made sure that is enabled in step 1). You can open Hyper-V Manager to review it

![](https://github.com/yoss123/test-automation-repo/blob/master/test-automation/WikiPics/HowToInstallDocker-11.JPG)

![](https://github.com/yoss123/test-automation-repo/blob/master/test-automation/WikiPics/HowToInstallDocker-12.JPG)