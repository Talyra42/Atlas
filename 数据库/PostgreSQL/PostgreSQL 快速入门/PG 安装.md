对于学习来说, 或者说真正的工作来说, 我们更喜欢使用 Docker 进行安装.

如果需要直接安装在机器上, 可以查看官网: [PostgreSQL](https://www.postgresql.org/)

首先需要拉取镜像

```bash
# 拉取镜像
docker pull postgres:12-alpine3.20
```

然后就可以启动容器了:

```bash
docker run --name my-postgres \
  -e POSTGRES_PASSWORD=mysecretpassword \
  -p 5432:5432 \
  -d postgres
```

这里的默认用户名叫做 `postgres`, 可以使用它和上面设置的密码来连接数据库.

![image](../../../_attachments/image-20260212211102-jhjztt1.png)

这样就安装成功了, 并且可以在这里进行 SQL 操作.
