```Docker build``` creates the image from which to start the container<br>
Docker build reference: https://docs.docker.com/engine/reference/commandline/build/<br>
```Docker run``` starts a new container from the specified image<br>
Docker run reference: https://docs.docker.com/engine/reference/run/ (you definitely should check out -it, -p, and -d)<br>
```docker images``` shows all images<br>
```docker ps``` shows running container<br>
```docker ps -a``` shows all containers<br>
```docker stop``` stops a container (use tab button to select)<br>
```docker start``` restarts a stopped container (use tab button to select)<br>
```docker exec -it <container name> bash``` let's you enter a running container<br>
if you are in a container and want to get out, type ```ctrl + p , ctrl + q```<br>
```docker container rm``` removes a container (use tab button to select)<br>
```docker container prune``` purges all containers<br>
```docker rmi``` removes an image (use tab button to select)<br>