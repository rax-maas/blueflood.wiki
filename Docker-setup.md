# Docker to spin up blueflood and its dependencies

We have an experimental docker support for spinning up cassandra and blueflood so you can start playing with APIs and focus on blueflood alone. This is not complete and we have been fixing things as we find them. If you would like to try out docker build demo/docker/Dockerfile is a good starting point.

```
sudo docker build /path/to/Dockerfile

sudo docker run -i -t -h localhost -p 9160:9160 19000:19000 20000:20000 ${DockerSHA} /src/start.sh
```