## Token 结构

之前做前端的时候，我们都见过 Token，可以仔细看看它的结构：

```txt
eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJ0b20ifQ.abc123xyz
```

仔细一看，其实分为三个部分，通过 `.` 进行分割，它们分别是：

```mermaid
graph LR
a[Header] --.--> b[Payload]
b --.--> c[Signature]

a --> _1[算法信息]
b --> _2[数据内容]
c --> _3[签名验证]
```

考虑到我们的 Token 是直接存储在客户端的，所以我们一定记住，Payload 中不要存放敏感信息，比如密码之类的。

一般来说，Payload 只存放：

```json
{
  "sub": "tom",        // 用户名
  "iat": 1710000000,   // 签发时间
  "exp": 1710086400    // 过期时间
}
```

那么用户是否可以伪造一个 Token 呢？可以，但是大概率无法正常使用，这就是第三个部分 Signature 了。

一般来说，Signature 是通过如下公式生成的：

```txt
Signature = HMAC256(Base64(Header) + "." + Base64(Payload), 密钥)
```

用户可以修改 Payload，但是用户不知道服务器密钥，所以无法生成正确的 Signature，服务器收到以后会重新计算签名，一样的才会通过。

## JWT 完整流程

简单说，JWT 的完成流程如下：

- 登录
  - 服务器验证用户名密码
  - 生成 JWT（用密钥签名）
  - 返回给客户端
- 之后每次请求
  - 客户端带上 JWT
  - 服务器验证签名是否合法
  - 验证是否过期
  - 合法放行

## 过期处理

JWT 的过期时间都放在 Payload 的 exp 字段里面，服务器每次验证 Token 时会检查这个时间。

过期了的话，一般有两种方案：

1. 简单方案：Token 过期直接返回 401，让用户重新登录
2. 好一些的方案：双 Token：accessToken + refreshToken

双 Token 的工作流程为：

- 登录
  - 返回 accessToken，比如两小时过期
  - 返回 refreshToken：比如一周过期
- accessToken 过期了
  - 用 refreshToken 获取一个新的 accessToken
  - 用户无感知，不需要重新登录
- refreshToken 过期了
  - 重新登录
