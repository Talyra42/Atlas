### 基础使用

再次练习一下 Go 自带的 Http 包.

```go
package main

import (
	"fmt"
	"net/http"
)

var addr = ":8080"

func Index(res http.ResponseWriter, req *http.Request) {
	res.Write([]byte("Hello World"))
}

func main() {
	http.HandleFunc("/index", Index)

	fmt.Println("Http runs on", addr)
	err := http.ListenAndServe(addr, nil)
	if err != nil {
		return
	}
}
```

如上, 就可以直接在 8080 端口开一个端口了, 访问就可以获取到 Hello World 字符串.

### 原生 http 的痛点

1. 对于请求参数的解析不方便, 因为不同的请求都不一样, 如果每个都需要单独处理就太麻烦了.
2. 路由不明了. 这里直接就一个路由函数, 包含所有的请求方式, 如果需要判断 GET 还是 POST, 则需要在整个函数里面判断, 在 RESTFUL 的情况下, 这样就不方便了. 我们更希望按照 http.GET 这种方式.
3. 响应处理比较原始. 现在就是返回 hello world, 但是我们更加需要返回一个 json 数据. 这样的话需要写很多的重复内容, 这不是很好.

### Gin 的优势

它可以根据请求框架区分请求框架, 另外也有现成的响应可以直接使用.
