# Dockerコンテナの作成

```sh
docker pull ubuntu:18.04 
docker images

docker run --name ubuntu1804 -it ubuntu:18.04 /bin/bash 
exit
```

https://www.kkaneko.jp/tools/docker/docker.html

# SSHへの接続

```sh
docker exec -it network_practice /bin/bash
```