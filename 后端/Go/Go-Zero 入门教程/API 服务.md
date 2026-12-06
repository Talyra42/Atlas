## 基础使用

### 创建 API 文件

直接看一个 api 文件吧.

```protobuf
// 定义请求和返回
type LoginRequest {
	Username string `json:"username"`
	Password string `json:"password"`
}

type LoginResponse {
	Code int    `json:"code"`
	Data string `json:"data"`
	Msg  string `json:"msg"`
}

// 用户信息的响应
type UserInfo {
	UserId   uint   `json:"userId"`
	UserName string `json:"username"`
}

type UserInfoResponse {
	Code int      `json:"code"`
	Data UserInfo `json:"data"`
	Msg  string   `json:"msg"`
}

// 服务 service 对于用户来说, 可以直接User
service Users {
	// 里面需要配置一个视图函数
	@handler login
	// 随后, 描述这个请求 入参是什么 出参是什么
	post /api/users/login (LoginRequest) returns (LoginResponse)

	@handler userInfo
	// 如果一个参数没有, 可以不写, 直接写另外一个参数
	get /api/users/info returns (UserInfoResponse)
}
```

如果需要转化为 go, 就是使用命令行:

```bash
goctl api go -api .\user.api -dir .
```

然后就生成了一个接口了.

> 另外这个时候, 也会瞬间格式化这个 API 文件, 还挺好的.

后续如果需要修改, 增加接口之类的, 建议直接删除生成的文件, 重新生成.

### 补充逻辑内容

由于这里有多个接口, 生成的 logic 文件夹下也有多个文件, 我们可以直接完善其中的内容.

![image](../../../_attachments/image-20260210203714-sje1sj9.png)

这里需要注意, 对应的接口要返回对应的内容.

![image](../../../_attachments/image-20260210203824-81ahzq3.png)

### 运行接口

直接运行就好:

```bash
go run .\users.go
```

然后就可以在 APIFox 进行调试了.

---

有意思的是, 如果这里有一些东西没传, 会自动的返回一个错误信息, 不需要手动进行处理.

![image](../../../_attachments/image-20260210204053-bh44u93.png)

如果字段都填写了, 则可以看到正常的输出.

![image](../../../_attachments/image-20260210204136-gnp4hs3.png)

同理, 另外的接口也是一样的, 满足规则即可:

![image](../../../_attachments/image-20260210204314-1ysew1d.png)

### 问题

可以看到这样做存在以下问题:

1. 响应如何封装
2. 统一 API 前缀
3. 用户信息接口应当进行 jwt 校验
4. API 文档怎么生成

## API 响应封装

### 移除旧内容

现在的每个接口都需要写一个 Code, Data, Message, 这样是不优雅的, 我们可以进行一个封装.

然后, 针对特殊情况进行特殊处理就好.

这里复制一份上面的 api 文件夹, 这里改成 `api_v2` 进行开发.

可以删除其他文件, 保留一个 api 文件就好.

```protobuf
type LoginRequest {
	Username string `json:"username"`
	Password string `json:"password"`
}

type UserInfoResponse {
	UserId   uint   `json:"userId"`
	UserName string `json:"username"`
}

service Users {
	@handler login
	post /api/users/login (LoginRequest) returns (string)

	@handler userInfo
	get /api/users/info returns (UserInfoResponse)
}
```

这里的 (string) 代表返回一个字符串, 虽然会报错, 但是不用管他.

直接生成代码:

```bash
goctl api go -api user.api -dir .
```

### 创建公共文件

基于根目录, 创建一个 `common`​ 目录, 里面创建一个 `response`​ 目录, 并且创建一个 `enter.go`.

其中, 编写如下代码:

```go
package response

import (
	"net/http"

	"github.com/zeromicro/go-zero/rest/httpx"
)

// Body 构造通用的响应体
type Body struct {
	Code int    `json:"code"`
	Data any    `json:"data"`
	Msg  string `json:"msg"`
}

// Response 这个方法需要获取四个参数
func Response(r *http.Request, w http.ResponseWriter, res any, err error) {
	// 判断是否正常
	if err != nil {
		body := Body{
			Code: 10001,
			Data: nil,
			Msg:  "错误信息在这里",
		}

		httpx.WriteJson(w, http.StatusOK, body)
		return
	}

	// 否则就是成功了
	body := Body{
		Code: 0,
		Data: res,
		Msg:  "Success",
	}
	httpx.WriteJson(w, http.StatusOK, body)
}
```

### 修改生成的代码

由于我们希望可以直接返回封装好的内容, 所以需要进行一个修改.

![image](../../../_attachments/image-20260211001715-ta4zp2m.png)

这里我们处理 handler 就好, 还有一个 userinfohandler 也是一样的, 把 if else 部分换成函数就好.

---

至此, 返回的格式已经固定了.

```json
{
    "code": 0,
    "data": null,
    "msg": "Success"
}
```

### 模板定制化

如果我们有一堆的接口, 那么每次生成都需要这样手动的一个个修改判断条件吗? 那真的太不好了.

所以我们可以修改模板, 避免每次生成都要改一次.

首先, 使用命令生成模板文件:

```bash
goctl template init
```

![image](../../../_attachments/image-20260211002256-yyrqtef.png)

接下来就可以去这个目录编辑这个文件了, 这个文件在上面这个路径的 api 文件夹中:

![image](../../../_attachments/image-20260211002359-rbnywlx.png)

我们修改的就是最后面的 if, else 语句, 所以可以直接修改一下 (原本的可以先注释掉, 防止万一)

```tql
// Code scaffolded by goctl. Safe to edit.
// goctl {{.version}}

package {{.PkgName}}

import (
	"net/http"

	"github.com/zeromicro/go-zero/rest/httpx"
  // ①
  "go-zero-study/common/response"
	{{.ImportPackages}}
)

{{if .HasDoc}}{{.Doc}}{{end}}
func {{.HandlerName}}(svcCtx *svc.ServiceContext) http.HandlerFunc {
	return func(w http.ResponseWriter, r *http.Request) {
		{{if .HasRequest}}var req types.{{.RequestType}}
		if err := httpx.Parse(r, &req); err != nil {
			httpx.ErrorCtx(r.Context(), w, err)
			return
		}

		{{end}}l := {{.LogicName}}.New{{.LogicType}}(r.Context(), svcCtx)
		{{if .HasResp}}resp, {{end}}err := l.{{.Call}}({{if .HasRequest}}&req{{end}})

    // if err != nil {
	 	// httpx.ErrorCtx(r.Context(), w, err)
		// } else {
		// 	{{if .HasResp}}httpx.OkJsonCtx(r.Context(), w, resp){{else}}httpx.Ok(w){{end}}
		// }
    // ②
    {{if .HasResp}}response.Response(r, w, resp, err){{else}}response.Response(r, w, nil, err)(w){{end}}
	}
}
```

前后的不变, 这里模板语法, 就是判断是否存在, 不存在返回 nil 即可.

另外上面的包也必须是一个固定的, 这里设计的真的不是很好, 多个项目直接就炸了 (除非保持这个习惯, 这个 response 永远放在这个地方, 并且实现的方式也不要变.)

现在直接生成 API, 就自动封装好了.

> [!note]
> 实话说, 我感觉这玩意不是很好用, 还不如直接创建呢

## API 前缀

比如对于用户而言, 我们的前缀都是 `/api/users`, 则可以这么写:

```protobuf
type LoginRequest {
	Username string `json:"username"`
	Password string `json:"password"`
}

type LoginResponse {
	Code int    `json:"code"`
	Data string `json:"data"`
	Msg  string `json:"msg"`
}

type UserInfo {
	UserId   uint   `json:"userId"`
	UserName string `json:"username"`
}

type UserInfoResponse {
	Code int      `json:"code"`
	Data UserInfo `json:"data"`
	Msg  string   `json:"msg"`
}

// 指定API前缀
@server (
    prefix: /api/users
)

service Users {
	@handler login
	post /login (LoginRequest) returns (LoginResponse)

	@handler userInfo
	get /info returns (UserInfoResponse)
}
```

下面就只需要写后面的就可以了, 使用的时候一摸一样.

## JWT 验证

### 基础配置

Go-Zero 内置了 JWT 认证, 当然也可以使用别的认证逻辑, 这里按照内置的方式进行实现.

只需要在编写 API 文件的时候, 在 `@server` 里面多加一个 JWT 就行.

```protobuf
type LoginRequest {
    Username string `json:"username"`
    Password string `json:"password"`
}

type LoginResponse {
    Code int `json:"code"`
    Data string `json:"data"`
    Msg string `json:"msg"`
}

type UserInfo {
    UserId uint `json:"userId"`
    UserName string `json:"username"`
}

type UserInfoResponse {
    Code int `json:"code"`
    Data UserInfo `json:"data"`
    Msg string `json:"msg"`
}

@server(
    prefix: /api/users
)
service Users {
    @handler login
    post /login (LoginRequest) returns (LoginResponse)
}

// 登录是不需要jwt校验的, 所以分开写
@server(
    prefix: /api/users
    jwt: Auth
)
service Users {
    @handler userInfo
    get /info returns (UserInfoResponse)
}
```

这里的 `@server`​ 和 `service` 是配套使用的, 所以可以分开进行单独的定义.

另外 `jwt: Auth` 是固定写法, 不变的.

---

现在生成的 config 中, 就多了一个 Auth:

![image](../../../_attachments/image-20260211084543-be6esna.png)

另外, 还需要配置一下各种规则, 在 etc 的 yaml 文件进行配置:

```yaml
Name: Users
Host: 0.0.0.0
Port: 8888
Auth:
  # 这里填的叫做密钥的盐值, 可以防止暴力破解
  AccessSecret: "u82b/axce+azae"
  # 过期时间, 单位秒
  AccessExpire: 3600
```

这里的规则和上面的 config 的规则是一一对应的.

### 编写 Token 生成工具

登录的时候签发一个 jwt 就好, 首先在 common 文件夹中, 再创建一个 jwts 包, 还是 `enter.go`.

另外这里需要安装一个 jwt 库:

```bash
go get -u github.com/golang-jwt/jwt/v4
```

另外实现获取 Token 的功能:

```go
package jwts

import (
	"github.com/golang-jwt/jwt/v4"
)

// GenToken 生成JWT token
// secretKey: 配置中的 AccessSecret
// iat: 当前时间戳
// seconds: 过期时间(秒)
// userId: 你的业务字段，会放入 payload 中
func GenToken(secretKey string, iat, seconds int64, userId uint) (string, error) {
	claims := make(jwt.MapClaims)
	claims["exp"] = iat + seconds
	claims["iat"] = iat

	// 这里的key "userId" 非常重要，后续在中间件中解析时 key 要对应
	claims["userId"] = userId

	token := jwt.NewWithClaims(jwt.SigningMethodHS256, claims)
	return token.SignedString([]byte(secretKey))
}
```

### 实现登录逻辑

完善一下 `loginlogic.go`, 一般来说就是校验密码, 然后调用工具生成 Token.

```go
func (l *LoginLogic) Login(req *types.LoginRequest) (resp *types.LoginResponse, err error) {
	// 一般先校验一下密码
	// 然后执行如下操作
	var userId uint = 1

	// 获取配置里面的两个字段
	accessSecret := l.svcCtx.Config.Auth.AccessSecret
	accessExpire := l.svcCtx.Config.Auth.AccessExpire
	now := time.Now().Unix()

	// 调用工具, 生成Token
	token, err := jwts.GenToken(accessSecret, now, accessExpire, userId)
	if err != nil {
		return nil, err
	}

	// 返回结果
	return &types.LoginResponse{
		Code: 200,
		Data: token,
		Msg:  "登录成功",
	}, nil
}
```

### 实现获取用户信息逻辑

由于在 API 声明中声明了使用 jwt, 所以这里会自动拦截请求, 校验 token.

```go
func (l *UserInfoLogic) UserInfo() (resp *types.UserInfoResponse, err error) {
	// 从jwt解析数据
	userIdNumber := l.ctx.Value("userId")

	var userId uint
	if userIdNumber != nil {
		if v, ok := userIdNumber.(json.Number); ok {
			idInt, _ := v.Int64()
			userId = uint(idInt)
		} else if v, ok := userIdNumber.(float64); ok {
			userId = uint(v)
		}
	}

	return &types.UserInfoResponse{
		Code: 200,
		Data: types.UserInfo{
			UserId:   userId,
			UserName: "Kaede",
		},
		Msg: "Success",
	}, nil
}
```

> [!warning]
> 这里的类型转换是必要的, 不然会出现访问错误的问题.

### 启动服务

启动后, 现在如果直接尝试获取用户信息, 会返回一个 401 错误:

![image](../../../_attachments/image-20260211091127-uabdq59.png)

可以先调用登录接口, 获取一个 token:

![image](../../../_attachments/image-20260211091232-jzxvcnq.png)

然后把这个 token 保存到 Headers 里面, 满足:

- Header Key: `Authorization`
- Header Value: `Bearer <token字符串>`

然后再次请求, 就可以看到请求成功了:

![image](../../../_attachments/image-20260211091813-1lelfcg.png)

## 生成API文档

最好用的还是APIFox, 但是APIFox不能直接用, 需要通过swagger来实现.

首先安装一个工具:

```bash
go install github.com/zeromicro/goctl-swagger@latest
```

然后还是环境变量, 前面应该已经添加了, 这里直接过了.

接下来就是生成一个json文件了.

```bash
goctl api plugin -plugin goctl-swagger="swagger -filename api.json" -api user.api -dir .
```

在目录执行, 生成一个 `api.json`, 可以得到:

![image](../../../_attachments/image-20260211094444-bzxq6tn.png)

然后可以直接导入APIFox了.

![image](../../../_attachments/image-20260211094544-q6m0k0o.png)
