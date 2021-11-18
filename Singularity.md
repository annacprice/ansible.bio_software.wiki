##Downloading containers for Singularity##
Singularity can interact with many container registires:
* Singularity Container Library (Sylabs)
* Docker Hub
* Singularity Hub

Pulling a container from the Singularity Container Library
```
singularity pull library://user/image
```
Pulling a container from Docker Hub
```
singularity pull docker://user/image
```
## Exec, Run and Shell ##
To enter a container
```
singularity shell image.sif
```
To run commands within the container from the host
```
singularity exec image.sif command
```
To execute the runscript of a container
```
 singularity run image.sif
```