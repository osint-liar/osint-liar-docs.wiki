The Docker implementation of OSINT LIAR is built on a Linux image. You can find the latest version of the OSINT LIAR API image by following this [link](https://hub.docker.com/u/osintliar).

### Running OSINT LIAR in Docker

Here are the instructions for running the docker image locally. 

```shell
docker network create --subnet=172.18.0.0/16 ol-net
docker volume create ol-api-volume # create a volume to persist OSINT LIAR's database
docker run -e USERS='YOUR_EMAIL@ADDRESS_YOU_REGISTERED_WITH' --ip 172.18.0.2 --network ol-net --expose 9906 --name ol-api -v ol-api-volume:/.local/share/Lia -v ol-api-volume:/usr/share/Lia osintliar/osint-liar-api # start the docker container and mount the data and log directories for persistence through restarts
```

### Docker Start 
After using the run command, you MOST use the command to start the container after stopping it. You will get an error otherwise.
`docker start ol-api`

### Configure the UI
You will receive and email that will help automate the registration process using through the OSINT LIAR Chrome extension. 
