## 如何使用 Docker Compose

Docker Componse 可以理解为一个批量管理容器的工具, 首先需要准备一个 `compose.yaml` 文件.

然后, 把所有需要启动的容器的各种配置, 全部写在这个文件里面.

随后, 就可以使用一些很简单的命令了:

- 上线: `docker compose up -d` (首次初始化并启动)
- 下线: `docker compose down` (全部关闭)
- 启动: `docker compose start x1 x2 x3` (有选择地启动一部分)
- 停止: `docker compose stop x1 x2` (有选择地停止一部分)
- 扩容: `docker compose scale x2=3` (启动 3 个 x2 实例)

## 案例 安装 WordPress

### 之前的方法

加入我们不使用 WordPress 的话, 我们会按照下面的步骤进行.

首先, 创建一个网络, 保证博客和数据库可以相互访问.

```bash
docker network create blogNetwork
```

随后, 创建一个 MySQL 实例:

```bash
docker run -d -p 3306:3306 \
-e MYSQL_ROOT_PASSWORD=123456 \
-e MYSQL_DATABASE=wordpress \
-v mysql-data:/var/lib/mysql \
-v /app/myconf:/etc/mysql/conf.d \
--restart always --name mysql \
--network blogNetwork \
mysql:8.0
```

这里会自动的下载镜像的.

再下载一个 WordPress:

```bash
docker run -d -p 8080:80 \
-e WORDPRESS_DB_HOST=mysql \
-e WORDPRESS_DB_USER=root \
-e WORDPRESS_DB_PASSWORD=123456 \
-e WORDPRESS_DB_NAME=wordpress \
-v wordpress:/var/www/html \
--restart always --name wordpress-app \
--network blogNetwork \
wordpress:latest
```

这样, 我们就可以直接访问 WordPress 了!

![image](../../_attachments/image-20260211194005-otwsnji.png)

具体 WordPress 就不说怎么用了, 就是一个成熟的博客系统而已, 根据需要进行使用.

### 存在的问题

如果有一个新的机器, 那么要迁移的话, 需要运行一堆的命令, 非常的麻烦.

### Compose 方法

只需要写一个文件即可, 具体规则可以查看 [Compose file reference](https://docs.docker.com/reference/compose-file/).

常用的顶级元素有:

- name 名字
- services 服务
- networks 网络
- volumes 卷
- configs 配置
- secrets 密钥

后两个用的比较少, 掌握前面四个就足够了.

这里可以直接编写一个 yaml 文件:

```yaml
# 名字, 可以随便自定义
name: myBlog

# 定义需要部署的服务 其实就是应用
services:
  mysql:
    container_name: mysql # 自定义容器名称
    image: mysql:8.0
    ports:
      - "3306:3306"
    environment:
      - MYSQL_ROOT_PASSWORD=123456
      - MYSQL_DATABASE=wordpress
    volumes:
      - mysql-data:/var/lib/mysql # 这里使用到了卷映射, 所以最下面也需要写, 目录挂载不需要
      - /app/myconf:/etc/mysql/conf.d
    restart: always # 是否开机自动启动
    networks:
      - blogNetwork

  # 另外一个同理实现
  wordpress:
    image: wordpress:latest
    ports:
      - "8080:80"
    environment:
      # 环境变量也可以使用 key value 的格式
      WORDPRESS_DB_HOST: mysql
      WORDPRESS_DB_USER: root
      WORDPRESS_DB_PASSWORD: 123456
      WORDPRESS_DB_NAME: wordpress
    volumes:
      - wordpress:/var/www/html
    restart: always
    networks:
      - blogNetwork
    depends_on:
      # 我们需要先启动MySQL, 所以可以设置一下依赖项
      - mysql

# 定义网络
networks:
  blogNetwork:

# 定义卷
volumes:
  mysql-data:
  wordpress:
```

然后直接写入一个 `compose.yaml` 文件, 启动的时候非常的简单.

```bash
docker compose up -d
```

如果文件名不是叫这个, 可以指定文件名:

```bash
docker compose -f xxx.yaml up -d
```

![image](../../_attachments/image-20260211195737-n5jafdg.png)

可以看到, 这里按照顺序进行了创建, 并且都添加了一些小的标识.

## 剩余命令补充

差不多, 如果需要停止的话, 还是直接 down 就好. (也可以指定文件)

![image](../../_attachments/image-20260211195919-dbaah9j.png)

这里会按照指定的顺序逐个进行移除, 容器直接就移除了. 但是为了安全起见, 这里不会移除占用的卷和外部文件.

如果需要全部删除的话, 可以增加一个 `--rmi` 参数, 这样就全部没了. (指定移除全部还是指定某几个东西)
