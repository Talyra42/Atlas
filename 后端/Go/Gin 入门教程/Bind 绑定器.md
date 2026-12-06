虽然前面的各种参数很好用, 但是使用的都是不同的方法, 我们可以通过绑定器, 更好的完成对参数的绑定.

### 查询参数

```go
package main

import (
	"fmt"

	"github.com/gin-gonic/gin"
)

type User struct {
	Name string `form:"name"`
	Age  int    `form:"age"`
}

func main() {
	r := gin.Default()

	r.GET("/user", func(c *gin.Context) {
		// 假设我确定传入的内容就是一个结构体的类型 那么就可以直接使用bind
		var user User

		// 直接bind 这里注意一下, 需要传入一个引用, 否则直接报错
		err := c.ShouldBindQuery(&user)
		if err != nil {
			// 如果不满足校验规则, 会直接报错
			fmt.Println(err)
		}
		fmt.Println(user)
	})

	err := r.Run("localhost:8080")
	if err != nil {
		return
	}
}
```

按照如下进行请求:

![|350](../../../_attachments/Pasted%20image%2020260205212351-20260207181639-1m99uo9.png)

则输出:

```txt
{Kaede 18}
```

如果啥都不传, 不会报错, 但是会返回空字符串和数字 0.

### 路径参数

> 这里的结构体后面的标签变了, 不是 form 了, 而是 uri, 如果不变的话, 将无法正常获取数据

```go
package main

import (
	"fmt"

	"github.com/gin-gonic/gin"
)

type User struct {
	Name string `uri:"name"`
	Id   string `uri:"id"`
}

func main() {
	r := gin.Default()

	r.GET("/user/:id/:name", func(c *gin.Context) {
		var user User

		// 解析 使用另外一个方法
		err := c.ShouldBindUri(&user)
		fmt.Println(err, user)
	})

	err := r.Run("localhost:8080")
	if err != nil {
		return
	}
}
```

访问的效果还是一样的, 没有就是默认值.

### 表单参数

这里使用的方法直接就是 `ShouldBind` 了, 没有任何的后缀或者别的东西.

```go
package main

import (
	"fmt"

	"github.com/gin-gonic/gin"
)

type User struct {
	Name string `form:"name"`
	Id   string `form:"id"`
}

func main() {
	r := gin.Default()

	r.POST("/user", func(c *gin.Context) {
		var user User

		// 表单参数
		err := c.ShouldBind(&user)
		fmt.Println(err, user)
	})

	err := r.Run("localhost:8080")
	if err != nil {
		return
	}
}
```

这里的标签还是 form, 注意一下.

### json 参数

最常见的了, 就是标签改为 json, 然后下面的方法也改成 json, 没了.

```go
package main

import (
	"fmt"

	"github.com/gin-gonic/gin"
)

type User struct {
	Name string `json:"name"`
	Id   string `json:"id"`
}

func main() {
	r := gin.Default()

	r.POST("/user", func(c *gin.Context) {
		var user User

		err := c.ShouldBindJSON(&user)
		fmt.Println(err, user)
	})

	err := r.Run("localhost:8080")
	if err != nil {
		return
	}
}
```

另外请求的时候, 在 APIFox 里面是在这里添加请求参数的:

![|400](../../../_attachments/Pasted%20image%2020260205213547-20260207181639-pkkwh5z.png)

### header 参数

一样的, 就是改一下变量名而已. 但是这里的 Tag 使用的是 header.

```go
package main

import (
	"fmt"

	"github.com/gin-gonic/gin"
)

type User struct {
	// 对于Header来说, 字段都是首字母大写的
	Name      string `header:"Name"`
	Id        string `header:"Id"`
	UserAgent string `header:"UserAgent"`
}

func main() {
	r := gin.Default()

	r.POST("/user", func(c *gin.Context) {
		var user User

		err := c.ShouldBindHeader(&user)
		fmt.Println(err, user)
	})

	err := r.Run("localhost:8080")
	if err != nil {
		return
	}
}
```

请求的时候在 Header 里面添加就好 (默认都是首字母大写的), 另外如果有 `-` 也是必要的, 不能省略了, 不然获取不了.

### binding 内置规则

#### 为空校验

已经默认提供了一些校验规则, 可以更加方便的进行校验.

```go
package main

import (
	"github.com/gin-gonic/gin"
)

type User struct {
}

func main() {
	r := gin.Default()

	r.POST("/user", func(c *gin.Context) {
		// 为空校验
		// 有的时候, 我们希望一个字段不能为空
		type User struct {
			Id  string `json:"id" binding:"required"`
			Age int    `json:"age"`
		}
		var user User
		err := c.ShouldBindJSON(&user)

		if err != nil {
			c.String(200, err.Error())
			return
		}

		c.JSON(200, user)
	})

	err := r.Run("localhost:8080")
	if err != nil {
		return
	}
}
```

现在如果这个字段没有, 就可以看到报错信息了:

![|525](../../../_attachments/Pasted%20image%2020260205233720-20260207181639-kgja0i7.png)

#### 长度校验

可以对字符串进行长度的校验

```go
type User struct {
	Id  string `json:"id" binding:"required,min=3,max=5"`
	Age int    `json:"age" binding:"len=2"`
}
```

这里如果有多个规则, 使用逗号进行分割, 但是不要乱加空格.

这里的 min 和 max 就是长度限制, len 就是直接指定一个长度, 其他的都校验不通过.

#### 数字大小校验

直接记住:

```txt
eq 等于
ne 不等于
gt 大于
gte 大于等于
lt 小于
lte 小于等于
```

比如下面对年龄进行校验:

```go
type User struct {
	Id  string `json:"id"`
	Age int    `json:"age" binding:"gte=18,lte=50"`
}
```

![|450](../../../_attachments/Pasted%20image%2020260205234231-20260207181639-tnscn8q.png)

#### 同级字段比较

比如输入两次密码, 那么我们不需要获取然后再比较了, 可以直接比较同级的字段:

```go
package main

import (
	"github.com/gin-gonic/gin"
)

type User struct {
}

func main() {
	r := gin.Default()

	r.POST("/user", func(c *gin.Context) {
		type User struct {
			Pwd   string `json:"pwd" binding:"required"`
			RePwd string `json:"rePwd" binding:"eqfield=Pwd"`
		}
		var user User
		err := c.ShouldBindJSON(&user)

		if err != nil {
			c.String(200, err.Error())
			return
		}

		c.JSON(200, user)
	})

	err := r.Run("localhost:8080")
	if err != nil {
		return
	}
}
```

![|431](../../../_attachments/Pasted%20image%2020260205234515-20260207181639-om87vko.png)

#### 枚举校验

即值只能是其中的单独的几个.

```go
package main

import (
	"github.com/gin-gonic/gin"
)

type User struct {
}

func main() {
	r := gin.Default()

	r.POST("/user", func(c *gin.Context) {
		type User struct {
			Method string `json:"method" binding:"oneof=m1 m2 m3"`
		}
		var user User
		err := c.ShouldBindJSON(&user)

		if err != nil {
			c.String(200, err.Error())
			return
		}

		c.JSON(200, user)
	})

	err := r.Run("localhost:8080")
	if err != nil {
		return
	}
}
```

这个代码中, method 必须是 m1~m3, 其他的都会报错.

![|500](../../../_attachments/Pasted%20image%2020260205234818-20260207181639-k6eyw8d.png)

#### 字符串校验

直接看规则, 不演示了:

```txt
contains 包含某些字符串
excludes 不包含某些字符串
startswith 字符串前缀
endswith 字符串后缀
```

#### 网络校验

```txt
ip
ipv4
ipv6
uri
url
```

### 自定义 binding 规则

```go
package main

import (
	"net/http"
	"strings"

	"github.com/gin-gonic/gin"
	"github.com/gin-gonic/gin/binding"
	"github.com/go-playground/validator/v10"
)

// 1. 定义待验证的结构体
// 使用 binding:"required,mustUser" 标签，其中 mustUser 是我们将要注册的自定义规则名
type SignUpParam struct {
	Age  uint8  `json:"age" binding:"gte=18,lte=130"`
	Name string `json:"name" binding:"required,mustUser"` // 自定义 tag
}

// 2. 定义自定义验证函数
// 必须符合 validator.Func 的函数签名
var mustStartWithUser validator.Func = func(fl validator.FieldLevel) bool {
	// 获取字段的值
	data, ok := fl.Field().Interface().(string)
	if !ok {
		return false
	}
	// 具体的验证逻辑：判断是否以 "user_" 开头
	return strings.HasPrefix(data, "user_")
}

func main() {
	r := gin.Default()

	// 3. 将自定义验证函数注册到 Gin 的 Validator 引擎中
	if v, ok := binding.Validator.Engine().(*validator.Validate); ok {
		// 注册验证器，标签名为 "mustUser"
		v.RegisterValidation("mustUser", mustStartWithUser)
	}

	r.POST("/signup", func(c *gin.Context) {
		var p SignUpParam

		// 绑定并验证
		if err := c.ShouldBindJSON(&p); err != nil {
			c.JSON(http.StatusBadRequest, gin.H{
				"error": err.Error(),
			})
			return
		}

		c.JSON(http.StatusOK, gin.H{
			"message": "success",
			"user":    p.Name,
		})
	})

	r.Run(":8080")
}
```
