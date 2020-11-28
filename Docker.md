# Dockerコンテナの作成

```sh
 docker run --name <image_name> --privileged --interactive --tty ubuntu bash
```

https://www.kkaneko.jp/tools/docker/docker.html

# SSHへの接続

```sh
docker exec -it --privileged network_practice /bin/bash
```

# 仮想ネットワークの初期コマンド

```sh
apt-get update;apt-get -y install iproute2 iputils-ping traceroute tcpdump dnsmasq netcat-openbsd python3 curl wget gawk dnsutils procps sudo
```

# 先頭を変えたいとき

https://www.softel.co.jp/blogs/tech/archives/2659