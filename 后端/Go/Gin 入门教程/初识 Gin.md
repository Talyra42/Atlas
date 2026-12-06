### 基础使用

首先需要安装第三方库:

```bash
go get github.com/gin-gonic/gin
```

随后, 这个 `go.mod` 文件里面就会有一些东西了:

![Pasted image 20260205104036](../../../_attachments/Pasted%20image%2020260205104036-20260207181639-p93ftw3.png)

接下来, 就是 Gin 框架的标准三步走:

```go
package main

import (
	"fmt"

	"github.com/gin-gonic/gin"
)

type Response struct {
	Code int    `json:"code"`
	Msg  string `json:"msg"`
	Data any    `json:"data"`
}

func Index(context *gin.Context) {
	// 这里是一个context对象
	// 浏览器的请求对象在这里 和原生就是一个封装的关系
	fmt.Println(context.Request)

	// 另外, 这里还提供了很多的方法可以使用 不多说先

	// 如果需要响应一个JSON, 直接使用context就好
	// 传入状态码和目标对象

	context.JSON(200, Response{
		Code: 200,
		Msg:  "Success",
		Data: map[string]any{},
	})
}

func main() {
	// 1. 初始化 通常使用r来表示
	r := gin.Default()

	// 可以在引擎上面加各种东西
	// 2. 挂载路由, 比如挂载一个GET请求的路由
	r.GET("/index", Index)

	// 3. 绑定端口并运行 不需要手动处理Handler
	r.Run("localhost:8080")
}
```

启动以后, 可以看到下面的日志, 这样我们的服务就启动了.

![Pasted image 20260205104526](../../../_attachments/Pasted%20image%2020260205104526-20260207181639-igdx6dy.png)

并且直接访问, 就可以看到 json 了.

![|204](../../../_attachments/Pasted%20image%2020260205104907-20260207181639-s93m3bg.png)

### 额外配置

我们可能不需要下面的 Debug 信息, 可以手动的进行设置:

```go
gin.SetMode(gin.ReleaseMode)
```

这个时候就只有必要的日志了, 没有其他的日志.
