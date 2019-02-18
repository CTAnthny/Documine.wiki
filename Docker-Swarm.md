## Overview

> *Docker Compose* is used to control multiple containers on a single system. Similar to the Dockerfile, there is a text file that describes the application: which images to use, how many instances, the network connections, etc.<a name="#fn-1"><sup>[1]</sup></a>

> *Docker Swarm Mode* tells Docker that you will be running many Docker engines and you want to coordinate operations across all of them. Swarm mode combines the ability to not only define the application architecture, like Compose, but to define and maintain high availability levels, scaling, load balancing, and more. With all this functionality, Swarm mode is used more often in production environments.<a name="#fn-1"><sup>[1]</sup></a>

## Initilization

> Most production swarms have at least three manager nodes in them and many worker nodes. Three managers is the minimum to have a true high-availability cluster with quorum. Note that manager nodes can run your container tasks the same as a worker node, but this functionality can also be separated so that managers only perform the management tasks.<a name="#fn-1"><sup>[1]</sup></a>

## Commands

* `docker swarm init --advertise-addr $(hostname -i)`<br>
  Starts a Swarm manager listening on the IP address returned by the `hostname -i` command.

* Add a worker to a swarm: <br>
  `docker swarm join --token <token> <host>`

* Add additional managers: <br>
  `docker swarm join-token manager`

* Check the number of swarms: <br>
  `docker node ls`

* Deploy stack: <br>
  `docker stack deploy --compose-file="docker-stack.yml" <name>`

## Concepts

* The *Leader* node is the main control node for all the mangers.
  
* A *stack* is a group of services that are deployed together: multiple containerized components of an application that run in separate instances. Each individual service can actually be made up of one or more containers, called tasks and then all the tasks & services together make up a stack.<a name="#fn-1"><sup>[1]</sup></a>

* The configuration file (example: `docker-stack.yml`) defines the entire stack: the architecture of the services, number of instances, how everything is wired together, how to handle updates to each service. It is the source code for the application design.

* `services:` are the individual application components, with configuration specifications for each (i.e., how that service should run)
  * The *image* is the container image used for the particular service
  * *Ports* and *networks* can be used internally or externally
  * *replicas* indicate the number of instances, or tasks, of this service that the Swarm managers should start with when the stack is brought up.

## <u>References</u>

[1](#fn-1): [Play with Docker (s1-swarm)](https://training.play-with-docker.com/ops-s1-swarm-intro/)
