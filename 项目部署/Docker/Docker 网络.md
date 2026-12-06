## 默认网络

网络可以帮助我们构建集群, 就是启动一堆的容器, 让容器访问另外一个容器.

假设我们有两个 docker 容器, 其中一个的外部端口是 80, 一个的外部端口是 81, 那么我们可以很快想到, 80 的可以通过外部网络, 直接访问 81 端口的服务.

但是这样真的好吗? 就好比你的同事, 找你的时候需要先到公司外面, 再回来找你一样.

Docker 安装以后, 就自带了一个 docker 网络, 可以使用 `ip a` 找一下 Docker 的网络.

![image](../../_attachments/image-20260211190951-fghqjon.png)

这个 IP 地址一般是不变的, 不同的机器的这个网址甚至都不会变.

所有的 Docker 容器, 启动以后, 都会自动的加入这个网卡当中. 可以查看一下一个容器的细节:

```txt
"Networks": {
    "bridge": {
    "IPAMConfig": null,
    "Links": null,
    "Aliases": null,
    "DriverOpts": null,
    "GwPriority": 0,
    "NetworkID": "5688bb2a8894ca3e4e9c8ae8216277274444d7917f6adf219d32f1b8ea201faa",
    "EndpointID": "88a06de9b39ca8ddfbfbe81140d96866d840e321eaac112207d01097f5b6a2cc",
    "Gateway": "172.17.0.1",
    "IPAddress": "172.17.0.2",
    "MacAddress": "fa:88:01:8f:1e:2f",
    "IPPrefixLen": 16,
    "IPv6Gateway": "",
    "GlobalIPv6Address": "",
    "GlobalIPv6PrefixLen": 0,
    "DNSNames": null
    }
}
```

这个网络部分已经可以看到它了.

并且 Docker 为每个容器都分配了唯一的 IP, 使用容器 IP+ 容器端口就可以访问了.

但是, 仍然不好, 因为 IP 随时会变化.

## 自定义网络

无论如何, 默认的 docker0 网络是不支持主机域名的, 我们需要自定义一个网络.

然后, 主机的名字就是网站的域名, 极大的方便了网站的访问.

首先需要创建一个自定义网络:

```bash
> docker network --help
Usage:  docker network COMMAND

Manage networks

Commands:
  connect     Connect a container to a network
  create      Create a network
  disconnect  Disconnect a container from a network
  inspect     Display detailed information on one or more networks
  ls          List networks
  prune       Remove all unused networks
  rm          Remove one or more networks

Run 'docker network COMMAND --help' for more information on a command.

> docker network create mynet
3323db907883eecd46095cb09720cf0f9ff4d9a0beafcefe62b776ddfcba8e5a
```

这样就有网络了, 启动容器的时候, 使用 `--network` 参数, 加入一个自定义网络.

```bash
root@instance-DX4bXZxf:~# docker run -d -p 99:80 --name app02 --network mynet nginx
4cd3081c47e9de22bc7b0094ebd803b4ea75fc1045184f1752468871d9d62330

root@instance-DX4bXZxf:~# docker ps -a
CONTAINER ID   IMAGE     COMMAND                  CREATED              STATUS              PORTS                                 NAMES
4cd3081c47e9   nginx     "/docker-entrypoint.…"   2 seconds ago        Up 2 seconds        0.0.0.0:99->80/tcp, [::]:99->80/tcp   app02
b88fa39d5648   nginx     "/docker-entrypoint.…"   About a minute ago   Up About a minute   0.0.0.0:88->80/tcp, [::]:88->80/tcp   app01
```

现在开始, 已经可以直接通过容器名称进行访问了, 比如这里进入 app01 容器, 然后访问 app02:

![image](../../_attachments/image-20260211192146-ei4d277.png)

这样就实现了容器之间的便捷通讯了.
