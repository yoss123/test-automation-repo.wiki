
**Containers**
* To view the containers that currently running:
<br>**docker ps** OR **docker container ls**
<br>Another way is to click on the Docker Desktop icon on the task bar

* To view the logs of a container:
<br>**docker container logs [container-id]**

* To view detailed information about a container:
<br>**docker container inspect [container-id]**

* To live stream the resources usage (CPU, memory usage, memory limit, and network IO metrics) of containers:
<br>**docker stats [container-id-1] [container-id-2] [etc.]**

* To change the cpu & memory allocation for the containers:
<br>Right-click on the Docker Desktop icon on the task bar -> Settings -> Resources and after making the changes click on 'Apply & Restart'

**Images**
* To view the images that installed on your docker:
<br>**docker images** OR **docker image ls**
<br>Another way is to click on the Docker Desktop icon on the task bar

**Misc**
* To view info about Docker client and server versions:
<br>**docker version**

For more commands go to the Docker documentation in the next link:
https://docs.docker.com/engine/reference/commandline/docker/