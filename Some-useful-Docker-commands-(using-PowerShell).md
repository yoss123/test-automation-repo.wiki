**[Docker Compose](https://docs.docker.com/compose/)** <br>
is a tool that was developed to help define and share multi-container applications. With Compose, we can create a YAML file to define the services and with a single command, can spin everything up or tear it all down.<br>
* **brew install docker-compose** - install/update docker-compose

**Colima (Open source alternative for Docker Desktop)**
* **brew install colima** - install the colima on the machine
* **brew uninstall colima** - uninstall colima
* **colima list** - list the configuration the colima is running on (CPU, mem, Arch etc.)
* **colima template** - enable to edit the colima list configuration (for example, to change the number of CPU the colima is running on)
* **colima delete** - delete the current colima installation
* **colima start/stop** - start/stop the colima (equivalent for starting/stoping docker desktop)

**How to release docker volumes**
* To learn more about cleaning docker resources (images, containers, volumes) review the docker documentation [here](https://docs.docker.com/config/pruning/)
* **docker volume ls** - list the docker volumes on the machine
* **docker ps** - list the active containers
* **docker container prune** - remove all active containers
* **docker volume prune** - remove all volumes

**Containers**
* **docker exec -ti {container_name_to_connect_to} bash** ; For example, docker exec -it ob_db bash ; Open terminal session with the docker container. (then you can run ls command, for example)

* **docker exec -ti {container_name_to_connect_to} /bin/sh** ; For example, docker exec -it ob_db /bin/sh ; Open terminal session with the docker container.

* **docker stop [container-id-1] [container-id-2] [etc.]** - stop the containers with the specified id's
<br> Also kill the processes in those containers

* **docker ps** OR **docker container ls** - List the containers that are currently running
<br>Another way is to click on the Docker Desktop icon on the task bar

* **docker container logs [container-id]** - show the logs of a container<br>
OR<br>
docker ps - to see the containers names<br>
docker logs {container_name}

* **docker container inspect [container-id]** - show detailed information on a container

* **docker stats [container-id-1] [container-id-2] [etc.]** - Live stream the resources usage (CPU, memory usage, memory limit, and network IO metrics) of containers. If containers id's are not specified then live stream ALL active containers.
<br>To lean more about Docker's runtime metrics go into the next link:
<br>https://docs.docker.com/config/containers/runmetrics/

**Images**
* **docker images** OR **docker image ls** - show the images that installed on your docker
<br>Another way is to click on the Docker Desktop icon on the task bar

**Misc**
* **docker version** - show info about Docker client and server versions
* **docker system prune** - delete all stopped containers, unused networks and dangling images

**Docker Desktop for Windows**
* To change the cpu & memory allocation for the containers:
<br>Right-click on the Docker Desktop icon on the task bar -> Settings -> Resources and after making the changes click on 'Apply & Restart'
<br>Learn more about Docker Desktop for Windows on the next link (User manual):
<br>https://docs.docker.com/docker-for-windows/

For more commands go to the Docker documentation in the next link:
https://docs.docker.com/engine/reference/commandline/docker/

**Troubleshooting**<br>
write /var/lib/docker/tmp/GetImageBlob3091246016: no space left on device<br>
2 ways to resolve this:
1. Increase disk space for docker via Docker desktop
2. docker system prune --all --force (to do some cleanup)