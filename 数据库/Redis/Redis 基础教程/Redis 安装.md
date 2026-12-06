## PHPStudy

鉴于我是Windows, 就直接使用PHPStudy进行安装了.

![image](../../../_attachments/image-20260209075130-euef91m.png)

这里下载第一个, 不是Client的, Client其实就是类似于一个数据库软件, 我们会使用Go来操作的, 不需要安装这个客户端.

---

随后, 我们还需要把bin添加到PATH, 这样我们就可以在控制台来访问它了.

![image](../../../_attachments/image-20260209075459-wax99er.png)

这里一定记得要启动redis, 不然这个控制台会报错的.

## Docker

如果只使用Docker安装redis的话, 那么只能在宿主机上使用redis服务器, 控制台里是不能使用的.

具体安装就是一个命令:

```bash
docker pull redis:5.0.5
docker run -itd --name redis --restart=always -p 6379:6379 redis:5.0.5 --requirepass "redis"
```
