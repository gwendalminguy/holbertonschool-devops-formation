# Persistence

The purpose of this small task is to approach **Docker** and concepts such as *volumes* and *persistence*.

## Interactions

This succession of commands will pull a `postgres` image, to build a container with a volume for persistence and interact with it:

| Step | Command | Purpose |
|:----:|:--------|:--------|
| 1 | `docker pull postgres:latest` | Pulls the latest `postgres` image. |
| 2 | `docker run -d --name hello-world -e POSTGRES_PASSWORD=password -v data:/var/lib/postgresql postgres` | Creates a container named **hello-world** in the background, using a named volume. |
| 3 | `docker exec -it hello-world psql -U postgres` | Starts an interactive `psql` session in the container. |
| 4 | `CREATE TABLE test (id SERIAL PRIMARY KEY, message TEXT);` | Creates a `test` table. |
| 5 | `INSERT INTO test (message) VALUES ('Hello World');` | Writes data in `test` table. |
| 6 | `CTRL-D` | Exits the container. |
| 7 | `docker rm -f hello-world` | ... |
| 8 | `docker run -d --name hello-world -e POSTGRES_PASSWORD=password -v data:/var/lib/postgresql postgres` | Rereates a container named **hello-world** in the background, using the same named  volume. |
| 9 | `docker exec -it hello-world psql -U postgres` | Starts another interactive `psql` session in the container. |
| 10 | `SELECT * FROM test;` | Reads the previously written data, proving persistence. |
| 11 | `CTRL-D` | Exits the container. |
| 12 | `docker rm -f hello-world` | Stops and removes the container. |
| 13 | `docker volume rm data` | Removes the named volume and its data. |

## Observations

1. A Docker volume has its own lifecycle, independent of the container using it, and removing a container does not remove its associated named volume.
2. Recreating a container with the same named volume makes previously stored data available again.
3. Removing the volume permanently deletes the data stored in it.
