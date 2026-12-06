## 目录挂载

我们知道, 可以通过 exec 进入容器, 然后再修改容器的内容, 但是这非常的不方便.

另外, 一旦容器被误删除了, 那么数据也都没了, 这是不好的.

所以我们最好是把目录映射一下, 也方便后续的备份操作.

---

我们可以创建一个新的目录, 比如 `/app/nginxHtml`, 然后告诉 docker, 这个目录对应的是某个容器内部的目录.

```bash
docker run -d -p 80:80 --name app01 -v /app/nginxHtml:/usr/share/nginx/html nginx
```

这里的 `-v` 参数就是映射的意思了. 这里还是前面代表主机, 后面代表容器.

这个时候, 由于目录不存在, 也会自动的进行创建.

这个时候啥都没有, 直接访问会看到:

![image](../../_attachments/image-20260211185014-8mv4fmn.png)

这是正常的, 因为默认现在是外面了, 所以 Nginx 认为目前没有数据, 可以写一个 index.html.

![image](../../_attachments/image-20260211185107-2r2qghc.png)

现在直接刷新, 就可以看到已经成功了

![image](../../_attachments/image-20260211185127-jsngmzn.png)

这样就可以非常方便的编辑文件了, 不再需要进入容器进行修改; 同时, 就算容器删除了, 这个文件也是存在的, 可以避免一些意外情况.

## 卷映射

如果我们需要修改这个 nginx 的配置文件, 我们也可以直接映射整个 conf 文件夹吗? 默认的文件是没有的, 除非提前放好默认文件.

这样会导致一开始和上面的目录挂载一样, 是一个空文件夹, 后续还要自己弄, 比较麻烦.

所以我们需要使用新的写法:

```bash
-v ngconf:/etc/nginx
```

虽然还是 `-v`, 但是这里没有目录了, 而是一个卷, 相当于直接进行了挂载.

这就是卷映射了.

```bash
docker run -d -p 80:80 --name app01 -v /app/nginxHtml:/usr/share/nginx/html -v ngconf:/etc/nginx  nginx
```

参数可以有多个, 所以这里可以写多个 `-v`.

---

如果需要查看卷的内容, docker 统一的放在了 `/var/lib/docker/volumes/<volume-name>` 里面.

![image](../../_attachments/image-20260211185819-7n6ej53.png)

这里面的所有文件就是我们容器里面的文件了.

![image](../../_attachments/image-20260211185900-d42b5h6.png)

当然, 这里面还嵌套了一个 `_data` 文件夹, 应该是用来隔离用的.

---

另外, 可以使用 `docker volume ls` 查看当前的所有卷.

![image](../../_attachments/image-20260211190015-x2h60p0.png)

同理, 也可以手动的创建卷.

```bash
docker volume create xxx
```

如果需要知道一个卷的位置, 可以使用 `inspect xxx` 查看.

![image](../../_attachments/image-20260211190126-8fwnstw.png)

可以看到这个卷的位置, 创建时间等等信息.
