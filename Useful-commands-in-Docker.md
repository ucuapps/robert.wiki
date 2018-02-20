# Useful commands in Docker

* To get info about accessible containers in Docker <br>
`docker ps --format "{{.Names}}"` 

* To import data files from personal computer to Docker container <br>
`docker cp c:\path\to\local\file container_name:/path/to/target/dir/`