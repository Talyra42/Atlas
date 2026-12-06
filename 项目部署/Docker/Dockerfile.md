## 制作镜像

例如说我们写好了一个程序, 我们就可以创建一个 dockerFile, 然后交给 Builder 进行打包, 打包

就类似于 Windows 的 iso 镜像, 可以直接给别人进行一系列的操作.

这里需要掌握一些语法:

|常见指令|作用|常见指令|作用|
| ------------| ------------------| ----------| --------------------|
|FROM|指定镜像基础环境|RUN|运行自定义命令|
|LABEL|自定义标签|CMD|容器启动命令或参数|
|EXPOSE|指定暴露端口|ENV|环境变量|
|COPY|复制文件到镜像|ADD|添加文件到镜像|
|ENTRYPOINT|容器固定启动命令|VOLUME|数据卷|
|||USER|指定用户和用户组|
|||WORKDIR|指定默认工作目录|
|||ARG|指定构建参数|

左边的比较重要, 右边的了解即可.

---

假设这里我们有一个 python 代码吧:

```python
print("Hello World")
```

我们可以直接把他进行一个打包.

```dockerfile
FROM python:3.12
LABEL author=kaedeshimizu
COPY main.py /main.py
ENTRYPOINT ["python", "/main.py"]
```

这样就可以使用一个命令进行构建了:

```bash
docker build -f Dockerfile -t mypytest:v1.0 .
```

构建的时候长这样:

![image](../../_attachments/image-20260211201949-2ydmy1t.png)

构建结束后, 可以尝试运行一下这个镜像.

![image](../../_attachments/image-20260211202320-zpwqqiy.png)

镜像制作结束!

## 镜像分层机制

其实镜像构建的过程中, 有一些东西都是重复使用的, 比如 Python, 可能这里用过一次, 别的地方再需要就直接拿过去用了, 这样可以节省一些性能, 空间.

容器如果要修改, 就是R/W 层, 而镜像只要不删除, 那么镜像的数据就是一直都在的.

![image](../../_attachments/image-20260211202544-bvt442r.png)
