## 启动 Nginx 服务

> 接下来都以 Linux 为例.

安装后, 直接使用 nginx 命令就启动了, 如果有信息反而是报错了.

![image](../../_attachments/image-20260215172434-52f8nqb.png)

这里的报错是因为我已经启动一个了, 没启动的话是不会报错的.

---

我们可以使用 grep 寻找一下 Nginx 的进程, 启动后会自动在后台运行.

![image](../../_attachments/image-20260215172552-ax5wt46.png)

> [!note]
> 这里的 master_process 是主进程, 用来管理各种配置文件.
>
> worker 就是工作进程, 用来处理实际请求, 类比老板和员工. 这里的员工数量可以自定义的.

## 常用命令

这里, 我们可以按照一个模板: `nginx -s signal`, 这里的 signal 可以是:

- quit: 优雅停止
- stop: 立即停止
- reload: 重载配置文件
- reopen: 重新打开日志文件

最常用的就是 reload 了, 每次修改配置文件都需要重新加载一下才好.

停止服务就不多说了, 直接 `nginx stop` 即可. 停止以后, 服务将无法正常继续访问.
