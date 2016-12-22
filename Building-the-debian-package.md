# Building the `.deb` file

1. Install [docker](https://docs.docker.com/engine/installation/) since this is how we're gonna roll
2. `git clone https://github.com/JonasGroeger/soundnode-app-debian/ && cd soundnode-app-debian`
4. `docker build -t soundnode-app-build .`
5. Remember the container id or name (get it with `docker ps -a`)
6. `docker cp $CONTAINER_ID_OR_NAME:/root/dist .`
7. `ls dist/`

[@JonasGroeger](https://github.com/JonasGroeger) maintains a repository at
[Packagecloud.io](https://packagecloud.io/JonasGroeger/soundnode) for ease of
installation.