Please run the following to "clean" a system of all containers, images, volumes, networks
NB: This will remove ALL Docker data so please use this sequence as a last resort

### Remove Containers
`docker stop $(docker ps -a -q)`

`docker rm $(docker ps -a -q)`

### Remove images
`docker rmi $(docker images -a -q)`

### Remove volumes
`docker volume rm $(docker volume ls -q)`

### Remove networks
`docker network rm $(docker network ls -q)`

### Clean up any unused data
`docker system prune -a —volumes -f`