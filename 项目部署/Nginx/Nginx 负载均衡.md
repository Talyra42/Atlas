## 基础使用

我们在 Nginx 中可以通过 upstream 进行配置.

这个配置项是在 Http 块里面写的, 但是在 Server 的外部.

一般来说, 我们会这么写:

```nginx
http {
    # ... 其他 http 配置 ...

    # 定义一个叫 "backend_servers" 的服务器组
    upstream backend_servers {
        server 192.168.1.10:8080;
        server 192.168.1.11:8080;
        server 192.168.1.12:8080;
    }

    # ... server 配置 ...
}
```

这里就是假设我们有三个服务器, 然后把他们都归属到 backend_servers 里面.

使用的时候, 直接在 server 块里面使用, 需要使用代理 proxy_pass, 后面的 IP 换成这个服务器组即可;

```nginx
server {
    listen 80;
    server_name www.example.com;

    location / {
        # 注意：这里写的是 http://组名
        proxy_pass http://backend_servers;
    }
}
```

## 负载均衡

假设我们服务器性能不一样, 就可以在原本的配置后面加一个参数, 参数越大代表性能越强.

```nginx
upstream backend_servers {
    server 192.168.1.10:8080 weight=3; # 接收 3 个请求
    server 192.168.1.11:8080 weight=1; # 接收 1 个请求
    server 192.168.1.12:8080 weight=1; # 接收 1 个请求
}
```

这种情况下, Nginx 会把更多的请求给到第一个服务器, 进而更好的利用服务器性能.

## ip_hash 策略

可以解决 Session 丢失问题, 毕竟都是不同的服务器了, 所以 token 啥的都是不通用的.

这里只需要加上一个字段, 就可以开启 ip_hash

```nginx
upstream backend_servers {
    ip_hash;  # 开启 ip_hash
    server 192.168.1.10:8080;
    server 192.168.1.11:8080;
}
```

这样, 同一个用户访问, 就永远是其中的一台服务器了.
