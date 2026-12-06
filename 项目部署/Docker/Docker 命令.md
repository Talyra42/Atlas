可以想象这样的一个需求:

启动一个 Nginx, 并且把首页换成自己的页面, 然后发布出去, 让所有人都可以使用.

大概分为下面的步骤:

```mermaid
graph LR
下载镜像 --> 启动容器 --> 修改页面 --> 保存镜像 --> 分享社区
```

有步骤了, 直接开始.

## 镜像操作

这里有四个命令:

- `docker search` 检索镜像
- `docker pull` 下载镜像
- `docker images` 列出镜像
- `dockedr rmi` 删除镜像

下载到的镜像格式为: `镜像名:标签(版本)`

---

可以先搜索一下 nginx 镜像:

![image](../../_attachments/image-20260211160500-hr68cyk.png)

后面有一个 OK, 代表是官方的镜像, 否则就是别人的. 我们可以使用 pull 进行下载:

```bash
docker pull nginx
```

随后, 可以使用命令查看一下下载下来的所有镜像:

```bash]
docker images
```

![image](../../_attachments/image-20260211160640-pl65u6i.png)

这里 latest 代表最新版本, 还有一个 ID, 这是唯一 ID. 后面就是大小之类的东西.

---

如果需要下载指定版本的镜像, 可以按照如下格式下载:

```bash
docker pull nginx:<版本号>
```

---

如果需要删除不需要的镜像, 直接使用如下命令, 比如我要把 mysql 删掉:

```bash
docker rmi <镜像名>:<版本号>
```

![image](../../_attachments/image-20260211160911-op61u8j.png)

## 容器操作

下载后, 我们就可以启动这个容器了, 这里有这些常见的命令:

- 运行: `docker run`
- 查看: `docker ps`
- 启动: `docker start`
- 停止: `docker stop`
- 重启: `docker restart`
- 状态: `docker stats`
- 日志: `docker logs`
- 进入: `docker exec`
- 删除: `docker rm`

下载的是镜像, 我们需要根据这个镜像启动一个容器.

下载的第一步就是 run!

![image](../../_attachments/image-20260211161321-zdwvwmn.png)

可以看到, 已经启动了, 只不过阻塞了当前的控制台, 我们先不要退出, 使用另外一个控制台看一下状态:

![image](../../_attachments/image-20260211161423-x8fys1r.png)

可以看到这个容器的各种状态, 镜像, 创建时间以及各种的状态. 一旦中断控制台, 这里的就没了.

> [!tip]
> docker ps 查看的是运行中的容器, 如果需要查看已经停止的容器, 需要加上一个 `-a` 参数.
>
> ![image](../../_attachments/image-20260211161610-99d8j4x.png)

不过我们可以再次启动这个容器, 只需要使用 start, 加上它的 ID 就行.

这里的 ID 可以只写这里 ID 的一部分, 不需要全部写完, 只要可以区分就可以了.

![image](../../_attachments/image-20260211161831-ri56tsd.png)

比如上面, 由于只有一个容器, 所以直接写两个字母都是可以的.

---

另外, 可以直接使用一个 docker restart, 不管这个容器开着没有, 都可以直接重新启动它.

![image](../../_attachments/image-20260211162013-75oyurz.png)

---

另外, 一个容器启动过程中会产生一些日志, 我们可能需要根据日志来排查一些东西, 就可以使用 logs 了.

![image](../../_attachments/image-20260211162125-ic3kii0.png)

然后使用 `Ctrl + C` 即可退出这个日志界面.

---

最后, 如果我们不需要这个容器了, 可以直接把他删掉:

![image](../../_attachments/image-20260211162236-iaw40a7.png)

> [!note]
> 可以看到, 如果一个容器还在运行, 除非强制删除, 否则是不能删除的, 一定要停下来再删除.

---

我们刚才发现, 直接 run 的话会阻塞控制台, 这不好. 另外这里的名字也是随机的, 我们可能需要自定义一个名字.

这里就要用到 run 的一些细节了, 参数可以写在 run 的后面和镜像的前面:

![image](../../_attachments/image-20260211162700-woxqp2p.png)

这里的 `-d`​ 代表后台访问, 这样就不会阻塞控制台了; `--name <参数>` 代表指定容器名称, 方便管理.

---

另外, 现在直接访问是没用的, 因为这里的端口其实是容器的 80 端口, 我们访问外部主机的端口, 则需要进行端口映射.

这里的参数是 `-p <主机端口>:<容器端口>`, 这样就可以实现端口映射了.

```bash
docker run -d --name mynginx -p 88:80 nginx
```

现在打开自己的 IP, 就可以看到已经开启端口了!

![image](../../_attachments/image-20260211163246-g9staqp.png)

并且如果这个时候再 ps, 就可以看到端口的信息了:

![image](../../_attachments/image-20260211163350-9bbwy3w.png)

这里后面的端口是可以重复的, 因为不同的容器的端口压根没有关系.

---

随后, 我们需要修改这个页面, 我们就需要进入这个容器了, 可以使用 docker exec 进入这个容器.

这里需要一个参数: `-it`, 代表我们需要和容器进行交互; 最后面还需要告诉他我们需要按照什么方式进行交互, 一般来说使用控制台就好.

```bash
docker exec -it mynginx /bin/bash
```

然后我们就进入这个容器了.

![image](../../_attachments/image-20260211164049-swnrj55.png)

可以看到这里的前面的前缀已经不是之前的东西了, 现在就代表我们进入了容器的 root 用户.

现在, 我们只能通过 echo 来修改, 因为这个容器很干净, 没有所谓的 vi 命令.

```bash
echo "<h1>hello World</h1>" > /usr/share/nginx/html/index.html
```

现在再次访问网页, 就已经变成我们写的东西了.

![image](../../_attachments/image-20260211164510-qi949md.png)

当然, 现在这么做还是比较繁琐的, 后续我们会通过存储, 把这个容器的某个目录映射到主机的真实文件夹.

## 保存镜像

我们已经改好了东西, 现在我们希望别人也可以使用我们的这个镜像, 打开直接就有一个 Hello World, 则可以使用如下命令:

- 提交: `docker commit`
- 保存: `docker save`
- 加载: `docker load`

比如说, 现在我要保存当前的这个容器为一个镜像:

```bash
docker commit -m "update index.html" mynginx mynginx:v1.0
```

这样我们在镜像页面, 就可以看到我们的自己做的一个镜像了:

![image](../../_attachments/image-20260211165236-jy8gke0.png)

---

另外也可以保存为一个单独的文件, 直接使用 save 保存为一个单独的文件出来:

![image](../../_attachments/image-20260211165428-5s2hiyy.png)

这样我们就可以通过文件的形式把我们的镜像分享给别人使用了.

---

另外, 如果我们拿到了别人的这种压缩包, 可以使用 load 方法进行读取.

![image](../../_attachments/image-20260211165655-coq1zo8.png)

这样, 我们就拥有了这个镜像了, 可以正常进行后续的操作.

## 分享镜像

如果我们希望全世界的人都可以访问我们自己做的这个镜像, 则可以使用如下命令:

- 登录: `docker login`
- 命名: `docker tag`
- 推送: `docker push`

对于第一步, 首先我们需要有一个账号.

![image](../../_attachments/image-20260211170042-91lf0a8.png)

有账号以后, 可以通过自己的用户名进行登录:

![image](../../_attachments/image-20260211170414-owkcch7.png)

其实这里不需要用户名, 因为会给一个链接, 点击以后填入验证码即可.

---

然后, 我们需要给自己的镜像改名, 改成 `用户名/镜像名:版本号`.

```bash
docker tag mynginx:v1.0 kaedeshimizu221/mynginx:v1.0
```

这样, 我们的镜像就可以进行发布了.

```bash
docker push kaedeshimizu221/mynginx:v1.0
```

成功发布后, 可以在 Hub 里面查看.

![image](../../_attachments/image-20260211170733-hb4gzjg.png)

然后可以自定义一些信息之类的, 这里就不说啦.
