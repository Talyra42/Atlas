Nginx 的配置文件是以 Block 进行分割的, 一般来说主要层级有:

1. Main: 文件的最外层
2. Events: 处理连接数等底层网络设置
3. Http: Web 服务核心服务
4. Server: 定义具体的虚拟主机, 比如一个域名对应一个 Server
5. Location: 定义 URL 路径怎么处理

## 全局与 Events

这是最基础的东西, 写在 conf 文件的最前面:

```nginx
user www-data; # 运行Nginx的用户
worker_processes auto; # 工作进程数量
pid /run/nginx.pid;
error_log /var/log/nginx/error.log;
include /etc/nginx/modules-enabled/*.conf; # 包含一些东西

events {
        worker_connections 768; # 单个进程允许的最大连接数
        # multi_accept on;
}
```

## Http

配置文件的核心容器, 所有的 Web 配置基本都在里面了.

```nginx
http {
        ##
        # Basic Settings
        ##
        sendfile on;
        tcp_nopush on;
        types_hash_max_size 2048;
        # server_tokens off;

        # server_names_hash_bucket_size 64;
        # server_name_in_redirect off;

        include /etc/nginx/mime.types;
        default_type application/octet-stream;

        ##
        # SSL Settings
        ##

        ssl_protocols TLSv1 TLSv1.1 TLSv1.2 TLSv1.3; # Dropping SSLv3, ref: POODLE
        ssl_prefer_server_ciphers on;

        ##
        # Logging Settings
        ##

        access_log /var/log/nginx/access.log;

        ##
        # Gzip Settings
        ##

        gzip on;

        # gzip_vary on;
        # gzip_proxied any;
        # gzip_comp_level 6;
        # gzip_buffers 16 8k;
        # gzip_http_version 1.1;
        # gzip_types text/plain text/css application/json application/javascript text/xml application/xml application/xml+rss text/javascript;

        ##
        # Virtual Host Configs
        ##

        include /etc/nginx/conf.d/*.conf;
        include /etc/nginx/sites-enabled/*;
}
```

这里面的配置会对所有的网站生效; 其中的 MINE Types 是最重要的, 没有他, 浏览器可能无法正确展示 CSS 或者图片.

## Server

如果我们只有一个服务器, 但是我们多个服务, 肯定是多个域名的.

这个时候, 我们的多个域名都只能指向服务器, 我们就可以使用 Server 了.

一个 Server 就对应了一个域名, 比如下面这样:

```nginx
http {
    # ... 其他 http 配置 ...

    server {
        listen       80;                 # 监听端口
        server_name  www.example.com;    # 域名

        # ... 这里包含 Location 块 ...
    }
}
```

> [!tip]
> 另外, 这里一般都有 include, 我们可以把需要的配置文件放在对应的目录里面.

## Location

它决定了用户访问不同路径的时候, 服务器具体要做些什么.

这里是 Nginx 最灵活的地方!

```nginx
server {
    listen 80;
    server_name localhost;

    # 场景 1: 访问静态页面 (如 HTML, CSS)
    location / {
        root   /usr/share/nginx/html;  # 网站根目录在哪里
        index  index.html index.htm;   # 默认首页文件
    }

    # 场景 2: 访问图片
    location /images/ {
        root /var/www/media;
    }

    # 场景 3: 反向代理 (转发给后端应用，如 Python/Node.js/Java)
    location /api/ {
        proxy_pass http://localhost:8080; # 转发给本机的 8080 端口
    }
}
```

这就是基础的配置文件了.
