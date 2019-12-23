## Docker common commands
```bash
//images
docker build -t name:tag // example docker build -t my-docker:v1.0
docker images //list image
docker rmi [imageId]

//container
docker container stop [container-id]

// compose
docker-compose up

//monitoring
docker ps //list running containers
docker stats //display a live stream of container(s) resource usage statistics
```

## Docker File
1. Start with FROM (inherit from an image)
2. Keywords
* ADD 
* COPY
* ENV
* EXPOSE
* FROM
* LABEL
* STOPSIGNAL
* USER
* VOLUME
* WORKDIR
