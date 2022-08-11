# Docker Commands

| Command| Description |
| ------ | ------ |
| docker pull \<image> | pull image from docker repository |
| docker pull \<image:tag> | pull specific image tag |
| docker run \<image> | pull if image is not yet in the local and run |  
| docker run -d \<image> | run image on detach mode |
| docker run --name \<name> \<image> | specify container name |
| docker run \<image:tag> | run specific image tag |
| docker run --net \<networkName> | run docker on network |
| docker ps | logs running container |
| docker ps -a | logs all container |
| docker images | docker images list |
| docker -p \<port:port> \<image> | run and bind ports |
| docker -p \<port:port> -d \<image> | run and bind ports on detach mode |
| docker start \<containerId> | start container |
| docker stop \<containerId> | stop container |
| docker logs \<containerId> | container log |
| docker logs \<containerName> | container log using container name |
| docker exec -it \<containerId> /bin/bash | container shell |
| docker exec -it \<containerName> /bin/bash | container shell |
| docker network ls | show networks list |
| docker network create \<networkName> | create docker network |
| docker rm \<containerId> | remove container |
| docker rmi \<imageId> | remove image |
| docker build -t \<image:tag> \<path> | build image |
| docker tag \<image:tag> \<repositoryDomain/image:tag> | tag image |
| docker push \<repositoryDomain/image:tag> | push image to docker repository |

# Docker-Compose

- docker-compose up -> start dockers
- docker-compose down -> stop dockers

```
version: <docker-compose version>
services:
	[containerName]:
		image: <docker image>
		ports: <bind ports>
		environment:
			- <environment variables>
		volumes:
			- <volumeName:path>
volumes:
	<volumeName>
```

# Dockerfile

```
FROM <image>
ENV <- environment variables
RUN <- execute any linux command
COPY <- copy command (executes on the HOST machine)
CMD <- execute entrypoint linux command
```

## Example:

```
FROM node:13-alpine

ENV MONGO_DB_USERNAME=admin \
    MONGO_DB_PWD=password

RUN mkdir -p /home/app

COPY . /home/app

CMD ["node", "server.js"]
```

# Docker Tutorial for Beginners
[![IMAGE ALT TEXT HERE](https://img.youtube.com/vi/3c-iBn73dDE/0.jpg)](https://www.youtube.com/watch?v=3c-iBn73dDE "Docker Tutorial for Beginners [FULL COURSE in 3 Hours]")

# References
- [docker-cli](https://docs.docker.com/engine/reference/commandline/cli/)
- [compose-cli](https://docs.docker.com/compose/reference/)
- [dockerfile](https://docs.docker.com/engine/reference/builder/)
- [compose file](https://docs.docker.com/compose/compose-file/)

