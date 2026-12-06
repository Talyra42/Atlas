## Windows

Nginx 是跨平台的, 直接安装就可以了.

Windows 下, 可以直接使用 PHPStudy, 也可以直接从官网进行下载. [Nginx 官网下载页面](https://nginx.org/en/download.html)

![image](../../_attachments/image-20260215170157-e0caajl.png)

下载以后, 其中的文件如下:

![image](../../_attachments/image-20260215170351-x0ihsna.png)

最重要的就是这个 `conf` 文件夹里面的东西.

启动以后, 访问 80 端口, 如果可以访问, 就代表服务启动成功了

![image](../../_attachments/image-20260215170550-r2jurif.png)

> 这里用的是 PHPStudy, 所以默认的页面比较特别, 具体配置还是可以自定义的.

## Linux

这个比较常用, 毕竟我们的服务器都是 Linux.

安装方式差不多, 如果可以的话, 使用 yum 之类的安装会方便很多, 手动安装还是下载压缩包, 启动就好.

这里介绍最常用的一种安装方式, 也是标准化的安装方式:

```bash
# 更新并安装
sudo apt update
sudo apt install nginx -y

# 启动+开机自启动
sudo systemctl start nginx
sudo systemctl enable nginx

# 查看运行状态
sudo systemctl status nginx

# 配置防火墙, 防止外部无法访问
sudo ufw allow 80/tcp
```

成功后, 会看到如下输出:

![image](../../_attachments/image-20260215171506-ucn6f1w.png)

启动后, 还是可以访问, 这里如果服务器是外国的, 直接访问服务器 IP 就可以看到了.

![image](../../_attachments/image-20260215171530-csvqmgw.png)

## Docker

感觉实际工作中 Linux 用的比较多, 不过 Docker 也简单, 就是拉取镜像就好.

首先可以试试搜索 nginx, 如果后面有个勾, 就是官方的:

![image](../../_attachments/image-20260215172230-62c2bmu.png)

然后就可以 pull 下载并且运行容器了.
