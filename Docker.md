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

# ip netnsの使い方

https://qiita.com/hana_shin/items/ab078b5552f5df029030
https://www.atmarkit.co.jp/ait/articles/1709/22/news019.html

# 仮想インタフェース一覧

https://developers.redhat.com/blog/2018/10/22/introduction-to-linux-interfaces-for-virtual-networking/