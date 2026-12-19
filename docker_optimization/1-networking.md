# Networking

The purpose of this small task is to approach **Docker** and concepts such as *networking*.

## Interactions

This succession of commands will create a network, and build two containers within this network that can communicate with each other:

| Step | Command | Purpose |
|:----:|:--------|:--------|
| 1 | `docker pull ubuntu:latest` | Pulls the latest `ubuntu` image. |
| 2 | `docker network create application` | Creates a network named **application**. |
| 3 | `docker run -dit --name api --network application ubuntu` | Creates a container named **api** in the background and attaches it to the previously created network. |
| 4 | `docker run -dit --name web --network application ubuntu` | Creates a container named **web** in the background and attaches it to the previously created network. |
| 5 | `docker exec -it api bash` | Starts an interactive `bash` session in the `api` container. |
| 6 | `apt update && apt install -y iputils-ping` | Updates package manager and installs `ping` utility. |
| 7 | `ping -c 1 web` | Pings the `web` container once. |
| 8 | `CTRL-D` | Exits the container. |
| 9 | `docker rm -f api web` | Stops and removes the containers. |
| 10 | `docker network rm application` | Removes the network. |

## Observations

1. Docker allows containers connected to the same custom bridge network to communicate with each other.
2. Docker provides an internal DNS service that resolves container names to their corresponding IP addresses.
3. Container communication does not require manually knowing or configuring IP addresses.
