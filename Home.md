Welcome to the microservice-catalog wiki!

## How to start microservice-catalog inside GCE

There is nice article available how to run **docker-compose** inside GCE instance: https://cloud.google.com/community/tutorials/docker-compose-on-container-optimized-os

Here are optimized steps:

1. Create GCE Instance using Container-Optimized OS boot image
2. Login using ssh
3. Clone repo:
`git clone https://github.com/tillias/microservice-catalog.git && cd microservice-catalog`
4. Launch docker-compose:
```
docker run --rm \
    -v /var/run/docker.sock:/var/run/docker.sock \
    -v "$PWD:$PWD" \
    -w="$PWD" \
    docker/compose:1.24.0 up
```
5. Copy external ip of your instance and visit http://instance-external-ip:8080