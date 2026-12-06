## 什么是 Axios

就和 [官网](https://axios-http.com/) 写的一样, 它是一个 HTTP 请求客户端, 适用于网页和 Node.js.

![image](../../../../_attachments/image-20260224142858-amzaec6.png)

浏览器端, 使用 Ajax 进行请求, Node.js 使用 http 进行请求.

他支持 Promise API, 支持取消请求等等. 反正 Ajax 可以的他都可以实现, 毕竟底层决定了上限.

> [!tip] 💡 开始之前
> 我们既然有了客户端, 就需要服务端.
>
> 这里的服务端直接使用 json-server, 假设有一个 `db.json` 文件:
>
> ```json
> {
>   "posts": [
>     { "id": "1", "title": "a title", "views": 100 },
>     { "id": "2", "title": "another title", "views": 200 }
>   ],
>   "comments": [
>     { "id": "1", "text": "a comment about post 1", "postId": "1" },
>     { "id": "2", "text": "another comment about post 1", "postId": "1" }
>   ],
>   "profile": {
>     "name": "typicode"
>   }
> }
> ```
>
> 那么可以直接:
>
> ```bash
> npx json-server db.json
> ```
>
> 这样不需要安装就可以创建一个服务进行 RESTful 请求了:
>
> ![image](../../../../_attachments/image-20260224143936-8r3yt7t.png)

## 基础使用

### 作为函数使用

这里创建一个 Vite + React 项目进行学习, 创建后安装 axios:

```bash
pnpm add axios
```

安装后就可以使用了, 比如创建一个 `src/api/post.ts`

```ts
// 直接引入 axios
import axios from "axios";

// 写一个接口 发送一个get请求
export const getUsers = () =>
  axios({
    // 请求方法
    method: "GET",
    //
    url: "http://localhost:3000/posts",
  });
```

那么就可以直接调用了, 和正常发送请求基本一致. 这里直接修改 `App.tsx`:

```tsx
import { getUsers } from "./api/user";

const App = () => {
  const handleClick = async () => {
    const res = await getUsers();
    console.log(res);
  };

  return (
    <div>
      <button onClick={handleClick}>Send</button>
    </div>
  );
};

export default App;
```

这里的 data 就是标准的返回的数据了.

![image](../../../../_attachments/image-20260224144911-c8fa4ll.png)

当然, 别的请求方法同理, 后面我们包装一个 request 以后, 就不再需要回来进行配置了.

### 其他使用方法

每次都需要单独写 method 还是不太方便, 这里也可以改一下, 使用函数式的方式来发送请求, 比如:

```ts
import axios from "axios";

export const getUsers = () => axios.get("http://localhost:3000/posts");
```

这样就直接进行了一个封装, 方便多了.

---

使用还是不多说了, 其实就是上面这样, 后续最多也就是加了一个中间件, 加了一层嵌套而已.

### Axios 响应结果的结构

还是以普通的请求为例:

![image](../../../../_attachments/image-20260224150352-0u5dhlr.png)

这里的结构大致如下:

- config: 配置文件.
- data: 返回的真正内容, 最重要的一点.
- headers: 响应头信息.
- request: 原生的 Ajax 请求对象 (毕竟底层用的这个东西, 这里也返回了)
- status: 状态码
- statusText: 状态字符串

### Axios 配置对象

这里注意几个核心配置项即可.

```ts
// 直接引入 axios
import axios from "axios";

// 写一个接口 发送一个get请求
export const getUsers = () =>
  axios.request({
    // 指定请求的对象
    url: "/posts",

    // 请求类型
    method: "GET",

    // 请求基地址, 上面就只需要写一个特别短的路径了.
    baseURL: "http://localhost:3000",

    // 请求拦截器 对请求的数据进行处理, 然后发送
    transformRequest: (data, headers) => {
      console.log("请求拦截器", data, headers);
    },

    // 响应拦截器 对响应的数据处理, 然后返回
    transformResponse: (data) => {
      console.log("响应拦截器", data);
    },

    // 自定义请求头
    headers: {
      // 比如携带 token
      Authorization: "xxxToken",
    },

    // 查询参数 也就是后面的 ?a=1&b=2
    // 这样写方便很多
    params: {
      a: 1,
      b: 2,
    },

    // 超时时间 单位 ms, 超过直接报错
    timeout: 5000,
  });
```

最常用的也就是这些了, 别的都不咋用, 反正工作中其他的没咋用过.

### Axios 默认配置

相当于全局设置吧, 比如 baseUrl, 肯定都是一样的, 则可以直接设置全局默认设置, 然后就不需要单独配置了.

常见的配置还有下面这些:

```ts
// 默认设置 后续会自动使用
axios.defaults.baseURL = "http://localhost:3000"; // 基地址
axios.defaults.method = "GET"; // 默认GET请求
axios.defaults.timeout = 3000;// 超时时间
axios.defaults.params = {
  id: 100, // 默认携带一个 ?id=100
};
```

反正所有的基本都可以指定默认值.

## Axios 实例

我们之前一直是直接使用 import 的 axios, 其实我们可以直接创建一个.

一般来说, 我们写在 `src/urils/request.ts` 中:

```ts
import axios from "axios";

// 创建 axios 实例
// 实例的功能和原本的 axios 基本一致
const request = axios.create({
  // 在这里写默认配置信息
  baseURL: "http://localhost:3000",
  timeout: 3000,
});

export default request;
```

然后接口代码中就可以使用这个了:

```ts
import request from "../utils/request";

export const getUsers = () => request.get("/users");
```

使用效果不变.

## Axios 拦截器

比较重要的一部分, 分为请求拦截器和响应拦截器.

请求拦截器会在发送之前处理请求的参数, 有问题可以直接取消请求.

响应拦截器会在收到请求之前处理返回的数据, 预处理结果.

---

一般来说, 这个东西配合 Axios 实例使用, 还是 `request.ts`

```ts
import axios from "axios";

// 创建 axios 实例
// 实例的功能和原本的 axios 基本一致
const request = axios.create({
  // 在这里写默认配置信息
  baseURL: "http://localhost:3000",
  timeout: 3000,
});

// 设置请求拦截器
request.interceptors.request.use(
  (config) => {
    console.log("拦截成功");
    return config;
  },
  (err) => {
    console.log("请求错误");
    return Promise.reject(err);
  },
);

// 设置响应拦截器
request.interceptors.response.use(
  (res) => {
    console.log("响应成功");
    return res;
  },
  (err) => {
    console.log("响应失败");
    return Promise.reject(err);
  },
);

export default request;
```

这里的顺序为:

```mermaid
graph LR
    A[请求拦截器] --> B[响应拦截器]
```

然后成功则成功, 失败则失败.

这里的 config 和 res 都是可以进行修改的, 比如请求的时候增加一个 token, 获取的时候解析某个字段等等.

比如, 我们只想要其中的一部分字段:

```ts
// 设置响应拦截器
request.interceptors.response.use(
  (res) => {
    // 返回一部分内容
    return {
      code: res.status,
      data: res.data,
    };
  },
  (err) => {
    console.log("响应失败");
    return Promise.reject(err);
  },
);
```

> [!warning]
> 这里如果使用 TS 会出现类型报错, 暂时不用管, 我们并不会直接在这里进行限制.
