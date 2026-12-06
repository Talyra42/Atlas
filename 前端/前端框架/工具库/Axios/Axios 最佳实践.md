标准的工程化环境中, 我们一般按照如下顺序使用 axios.

> 仅仅代表个人经验, 也可以有其他的可以跑通的工程化模式.

通常, 直接在 `src/utils/request.ts` 中写入如下代码, 也就是所谓的创建请求工具:

```ts
/* eslint-disable @typescript-eslint/no-explicit-any */
import axios, { type AxiosRequestConfig, type AxiosResponse } from "axios";

// 定义后端返回的通用数据结构
export interface BaseResponse<T = any> {
  code: number;
  data: T;
  message: string;
}

// 创建 axios 实例
const service = axios.create({
  baseURL: "http://localhost:3000",
  timeout: 10000,
  headers: {
    "Content-Type": "application/json",
  },
});

// 请求拦截器
service.interceptors.request.use(
  (config) => {
    // 可以直接处理 Token
    const token = "xxx";
    // token 存在则携带 携带方式和后端需求保持一致
    if (token && config.headers) {
      config.headers.Authorization = `Bearer ${token}`;
    }
    return config;
  },
  (err) => {
    return Promise.reject(err);
  },
);

// 响应拦截器
service.interceptors.response.use(
  (response: AxiosResponse<BaseResponse>) => {
    // 直接获取后端的实际数据
    const res = response.data;

    // 根据后端自定义的业务状态 进行全局处理
    if (res.code !== 0) {
      console.error("业务错误: ", res.message);

      // 可以进一步细分错误
      if (res.code === 401) {
        // 登录过期, 退出登录 提示重新登录
        console.log("重新登录");
      }

      // 最后统一报错
      return Promise.reject(new Error(res.message || "Error"));
    }

    // 成功直接返回
    return res.data;
  },
  (err: any) => {
    // 在这里处理 HTTP 层面的错误信息
    const status = err.response?.status;
    let errorMessage = "网络错误，请稍后重试";

    switch (status) {
      case 400:
        errorMessage = "请求参数错误";
        break;
      case 401:
        errorMessage = "未授权，请重新登录";
        break;
      case 403:
        errorMessage = "拒绝访问";
        break;
      case 404:
        errorMessage = "请求的资源不存在";
        break;
      case 500:
        errorMessage = "服务器内部错误";
        break;
      default:
        break;
    }

    console.error(`[HTTP Error]: ${errorMessage}`, err.message);
    return Promise.reject(err);
  },
);

// 最后进行包装 方便使用
const request = {
  // 提供各种支持泛型的方法
  get<T = any>(url: string, config?: AxiosRequestConfig): Promise<T> {
    return service.get<any, T>(url, config);
  },

  post<T = any>(
    url: string,
    data?: any,
    config?: AxiosRequestConfig,
  ): Promise<T> {
    return service.post<any, T>(url, data, config);
  },

  put<T = any>(
    url: string,
    data?: any,
    config?: AxiosRequestConfig,
  ): Promise<T> {
    return service.put<any, T>(url, data, config);
  },

  delete<T = any>(url: string, config?: AxiosRequestConfig): Promise<T> {
    return service.delete<any, T>(url, config);
  },

  // 暴露原始实例以应对极少数需要获取完整 response headers 的特殊场景
  instance: service,
};

export default request;
```

随后, 可以定义对应的 api 接口:

```ts
import request from "../utils/request";

// 提供类型
interface IPost {
  id: string;
  title: string;
  views: number;
}

export const getPosts = () => request.get<IPost[]>("/posts");
```

使用的时候, 就可以直接得到代码提示了:

```tsx
import { getPosts } from "./api/post";

const App = () => {
  const handleClick = async () => {
    const res = await getPosts();
    console.log(res);
    res.forEach((i) => {
      console.log(i.id, i.title, i.views);
    });
  };

  return (
    <div>
      <button onClick={handleClick}>Send</button>
    </div>
  );
};

export default App;
```

编辑器会提供这样的提示:

![image](../../../../_attachments/image-20260224163236-ouil2eh.png)

---

> [!warning]
> 注意, 定义的响应类型一定要和后端保持一致, 否则可能导致无法正常使用的情况.
