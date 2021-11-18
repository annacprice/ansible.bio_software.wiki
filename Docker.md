## Working with Docker Hub ##

Search Docker Hub for images
```
docker search searchterm
```
Download an image from Docker Hub
```
docker pull user/image
```

## Finding Image and Container Information ##
List all running containers
```
docker ps
```
List all containers and their status
```
docker ps -a
```
List all downloaded images
```
docker images
```

## Working with Images and Containers ##
Build an image from a Dockerfile
```
docker build -t imagename -f path/to/Dockerfile
```
Run an image, creating a container
```
docker run user/image
```
Run an image, while attaching a volume
```
docker run -v /absolute/path/to/files:/path/in/container user/image
```
Run an image with an interactive terminal
```
docker run -it user/image
```
Run an image, and delete the container once it's stopped running
```
docker run --rm user/image
```
Start/stop a container
```
docker start/stop containerid
```

## Deleting Images and Containers ##
Delete a container
```
docker rm -f containerid
```

Delete an image
```
docker rmi imagename
```

Stop and delete all containers
```
docker stop $(docker ps -aq)
docker rm $(docker ps -aq)
```

## Working with volumes ##
Volumes are used to manage data in Docker. By default the data in a container will not persist when the container is destroyed. As such we store our input and output files for the containerized software in a directory on the host machine, which we attach as a volume. So even when the container is stopped the files will persist.

We can attach a host volume to any directory in the container using the -v flag. Note that when attaching a volume you must provide Docker with the absolute (full) path.
```
docker run -v /path/to/volume/on/host:/path/to/directory/in/container imagename
```