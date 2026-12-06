Etcd是一个高可用的分布式键值存储系统, 主要用于共享配置信息和服务发现. 它采用Raft一致性算法来保证数据的一致性, 并且支持对数据进行监视和更新.

## 为什么要用etcd

主要是用于微服务的配置中心, 服务发现. (没了, 它的作用比较有限)

如果说为什么不用redis, 而是使用etcd, 是因为**它的数据可靠性更强.**

例如, 我们需要知道一个rpc地址, 我们怎么知道呢? 当然不能固定, 因为IP可能出现变化, 并且我们不能重启应用程序.

所以我们最好的方式就是存在Etcd里面.

## 安装

非常的简单, 直接前往官网: [etcd-io/etcd](https://github.com/etcd-io/etcd/releases) 然后下载自己的版本就好. 这里我是Windows, 直接下载Windows版本的.

解压后里面有这些文件:

![image](../../../_attachments/image-20260210175653-h4yqpky.png)

直接添加到环境变量就行, 这里面自带了客户端和服务端.

安装后可以直接看看有没有用.

![image](../../../_attachments/image-20260210175842-fv4f4zg.png)

## 常用命令

首先记得启动服务端, 也就是直接运行 `etcd`, 否则无法正常操作数据库.

### 设置与获取值

它不像其他数据库需要连接, 这里可以直接设置.

```sql
etcdctl put rpc.order 127.0.0.1:7001
```

这样, 就存放了一个数据了. 我们可以通过 get 获取其中的值.

```plaintext
PS C:\Users\Kaede> etcdctl.exe get rpc.order
rpc.order
127.0.0.1:7001
```

这里获取到的是key和value, 都拿到了, 如果我们只需要其中的值, 可以使用参数:

```bash
etcdctl get rpc.order --print-value-only
```

这样就只有值了.

---

另外, 如果有相同前缀的, 比如再添加一个:

```bash
ectdctl set rpc.user 127.0.0.1:7002
```

那么可以使用 `--prefix` 参数来查看.

```txt
PS C:\Users\Kaede> etcdctl get rpc --prefix
rpc.order
127.0.0.1:7001
rpc.user
127.0.0.2:7002
```

### 监听值的变化

使用watch来监听一个值是否变化.

```bash
etcdctl watch rpc.user
```

![2602101620](../../../_attachments/2602101620-20260210180703-eb5jgtr.gif)

只要变化了, 就会输出变化的方法, 变化的值以及修改后的值是什么.

### 删除值

使用 `del` 命令, 可以删除一个值.

```txt
PS C:\Users\Kaede> etcdctl del rpc.user
1
PS C:\Users\Kaede> etcdctl del rpc.user
0
PS C:\Users\Kaede> etcdctl get rpc.user
PS C:\Users\Kaede>
```

啥都没输出, 其实就是没有的意思.
