# Useful commands in Docker

* To get info about accessible containers in Docker <br>
`docker ps --format "{{.Names}}"` 

* To import data files from personal computer to Docker container <br>
`docker cp c:\path\to\local\file container_name:/path/to/target/dir/`

<br>

`Error response from daemon: Conflict. The container name  is already in use by container. You have to remove (or rename) that container to be able to reuse that name.`

* To checkout if docker container exists in the system <br>
`docker ps -a`

* Remove container, if it exists in the system <br>
`docker rm container_name`

* Discard uncommitted changes<br>
`git reset --hard`