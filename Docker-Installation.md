The Docker implementation of OSINT LIAR is built on a Linux image. You can find the latest version of the OSINT LIAR API image by following this [link](https://hub.docker.com/u/osintliar).

### Running OSINT LIAR in Docker

Here are the instructions for running the docker image locally. 

```shell
docker volume create ol-api-volume # create a volume to persist OSINT LIAR's database
docker run -e USERS='dcardin@bakerstreet.llc' --expose 9906 --name ol-api -v ol-api-volume:/.local/share/Lia -v ol-api-volume:/usr/share/Lia osintliar/osint-liar-api # start the docker container and mount the data and log directories for persistence through restarts
docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' ol-api # get the ip address of the container
```

### Configure the UI
Docker will assign its own IP address..