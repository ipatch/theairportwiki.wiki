[💳](https://stackoverflow.com/a/38995167/708807) When using docker on on macOS, the images / containers are stored in<br />
```shell
/Users/$USER/Library/Containers/
/Users/$USER/Library/Containers/com.docker.docker/Data/
```

Create a docker container based on CentOS 7 and drop-in to a bash prompt.
```shell
docker container run --rm -it centos:7 bash
```
> --rm remove the docker container when it exits.<br />
> -i interactive<br />
> -t open a pseudo tty<br />

To create a bridged docker network
```shell
docker network create <networkName>
```

Note: docker images do not contain a kernel, kernel modules (device drivers)

Docker images can be found at the below link<br />
[🐳](hub.docker.com)

To show the history of a docker image
```shell
docker history <imageName>
```

To learn about tagging in docker
```shell
docker image tag --help
```

To push the latest changes of an image to the docker hub
```shell
docker image push <docker_username/image_name>
```
> Make sure you are logged into the docker hub before pushing changes.
```shell
docker login
```

Note: after logging in with `docker login` the below file is written to store docker hub credentials.
> /$HOME/$USER/.docker/config.json

To build a custom docker image locally within the current directory
```shell
docker image build -t <tag_name> .
```
> -t specify a tag name for the current image being built.

_To preserve sanity 👩‍⚕️ put the things that change the **least at the top** of the Dockerfile, and things that change the **most at the bottom** of the Dockerfile._

To cleanup unused volumes left behind from Docker containers
```shell
docker volume prune
```

>Docker compose comes bundled with the official Docker.app bundle from docker.com
[💳](https://docs.docker.com/compose/install/)

---
### A simple docker workflow [💳](https://stackoverflow.com/a/19586345/708807)
First get the <container_id> of the docker container to save.
```fish
docker ps -l
```
Then commit the changes you have made to the container.
```fish
docker commit <container_id> <docker_user_name>/<changes_made>
```
Then to load your container with the committed changes
```fish
docker run <docker_user_name>/<changes_made>
```
Current command to launch docker image / container
```fish
docker run -it -v cross:/opt ipatch/debian-lenny-netbsd-git-tmux-jan26-remix /bin/bash
```
---

To copy some data ie, a file / directory from a docker container to the host OS
```fish
docker cp <name_of_docker_container>:/path/to/file /path/on/host/
```
> When copying a directory and all files within the directory from a docker container to the host use a trailing `/`
Example,
```fish
docker cp <name_of_docker_container>:/path/to/directory/of/files/ /path/on/host/
```
> To find the name of a docker container
```fish
docker ps -a
```
---
### Useful Links
  * Useful link about transferring files to, from, and between containers, [🔗](https://medium.com/@gchudnov/copying-data-between-docker-containers-26890935da3f)
  * [Acquiring build time dependencies for Alpine Linux](https://stackoverflow.com/a/42366740/708807)