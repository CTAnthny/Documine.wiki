## Commands

* List system-wide docker information: <br>
  `docker info`

* `docker run`
  (publish to port): <br>
  `-p 4000:80`
  (detach mode, run in the background): <br>
  `-d`

* Run image from a registry: <br>
  `docker run username/repository:tag`

  Images<HR>
* List all iamges: <br>
  `docker image ls -a`

* Remove specificed image: <br>
  `docker image rm <image id>`

  Containers<HR>
* `docker container --help`
* List all containers: <br>
  `docker container ls`
  (*all* containers):
  `--all / -a`
  (only display numeric IDs):
  `--quiet / -q`

* Show all running containers: <br>
  `docker ps` <br>
  (show even stopped containers) <br>
  `docker ps -a`

* Display the logs of a container: <br>
  `docker logs --follow <container>`

  Services<HR>
* `docker service --help`
* List running services: <br>
  `docker service ls`

* List associated tasks: <br>
  `docker service ps <service>`

* Inspect task or container: <br>
  `docker inspect <task or container>`

  Volumes<HR>
* `docker volume --help`
* List all volumes: <br>
  `docker volume ls`

  Stacks<HR>
* List stacks or apps: <br>
  `docker stack ls`

* Tear down an app: <br>
  `docker stack rm <appname`

  Swarm<HR>
* Take down a node swarm: <br>
  `docker swarm leave --force`

  Prune<HR>
* Remove unused (stopped) containers, networks, (dangling) images, and build cache: <br>
  `docker system prune`
  (by default volumes are not removed without the flag):
  `--volumes`
  (unused images)
  `-a / --all`
  (override confirmation)
  `-f / --force`
  (may also be used individually):
  `docker container prune` (stopped containers), `docker volume prune`, `docker image prune`

* Stop one or more containers (graceful): <br>
  `docker stop <container>`
  (all):
  `docker stop $(docker ps -a -q)`

* Kill all running containers (not graceful): <br>
  `docker kill $(docker ps -q)` <br>
  (A stopped container has no running process)

* Delete all stopped containers: <br>
  `docker rm $(docker ps -a -q)` <br>
  `docker container rm $(docker container ls -a -q)`

* Delete all images: <br>
  `docker rmi $(docker images -q)` <br>
  `docker image rm $(docker image ls -a -q)`

* Stop and prune one-line: <br>
  `docker container stop $(docker container ls -a -q) && docker system prune -a -f --volumes`