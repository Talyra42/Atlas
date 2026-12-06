## 定义接口

Next.js 之所以能够这么受欢迎, 还有就是因为它可以做全栈开发, 就是我们可以直接实现后端代码.

同理, 他也会根据文件的路径, 生成一系列的后端 API. 具体参考文档: [Route Handlers](https://nextjs.org/docs/app/getting-started/route-handlers)

这里的路径映射规则是根据 api 目录进行映射:

![image](../../../../_attachments/image-20260218190104-hz98rrd.png)

比如这里定义一个 `/api/blog/route.ts` 出来.

![image](../../../../_attachments/image-20260218190345-tfpwgn6.png)

写完, 我们就实现了定义后端接口了.

> [!note] ✏️ 定义请求
> Next.js 遵循 RESTful API 的规范, 有如下请求方法:
>
> ```ts
> export async function GET(request) {}
>
> export async function HEAD(request) {}
>
> export async function POST(request) {}
>
> export async function PUT(request) {}
>
> export async function DELETE(request) {}
>
> export async function PATCH(request) {}
>
> //如果没有定义OPTIONS方法，则Next.js会自动实现OPTIONS方法
> export async function OPTIONS(request) {}
> ```
>
> 这里的所有方法都是全部大写的, 否则无法正常使用.

接下来可以在前端进行调用:

```tsx
"use client";

import { useEffect, useState } from "react";

const Index = () => {
  const [msg, setMsg] = useState("");
  const fetchData = async () => {
    const { message } = await (await fetch("/api/blog")).json();
    setMsg(message);
  };

  useEffect(() => {
    fetchData();
  }, []);
  return <div>{msg}</div>;
};

export default Index;
```

现在访问网页, 就可以看到网络请求, 并且返回结果了.

![image](../../../../_attachments/image-20260218190922-uq124dp.png)

## 获取参数

既然都用到请求了, 那么我们当然需要获取其中的一部分信息.

主要的参数类型就三种: 查询参数 Query, 路由参数 Params 和请求体参数 Body.

### 查询参数

就是类似于 `/task?id=xxx` 这种后面的参数, 我们经常在 GET, DELETE 请求中使用.

这里可以直接使用标准的 Web API URL 对象, 解析出来.

```tsx
import { NextResponse, NextRequest } from "next/server";

// 模拟 GET 请求
export const GET = async (req: NextRequest) => {
  // 首先获取URL路径
  const url = req.url;

  // 然后解析URL路径
  const { searchParams } = new URL(url);

  // 然后使用 get 方法获取对应字段的值
  const id = searchParams.get("id");

  return NextResponse.json({
    msg: "查询成功",
    data: {
      id,
    },
  });
};
```

现在发送一个请求, 就可以获取这种查询参数了.

![image](../../../../_attachments/image-20260222085735-f1w0apz.png)

### 路由参数

假如这里的 api 接口路径为: `/app/api/user/[id]/route.ts`, 则这里需要通过第二个参数来获取.

```ts
import { NextResponse, NextRequest } from "next/server";

// 模拟 GET 请求
export const GET = async (
  req: NextRequest,
  context: {
    // 这里的 ID 对应了文件夹的名称
    params: Promise<{ id: string }>;
  },
) => {
  // 获取路径上的动态ID
  // 这里需要注意, 需要异步获取
  const { id } = await context.params;

  return NextResponse.json({
    msg: "查询成功",
    data: {
      id,
    },
  });
};
```

一定注意, 这里使用的是异步获取, 不是同步获取的.

![image](../../../../_attachments/image-20260222090330-6sw61kc.png)

### 请求体参数

最常见的, 获取 JSON 数据. 这里需要使用 `.json()` 进行解析, 然后就可以获取了.

```ts
import { NextResponse, NextRequest } from "next/server";

// 模拟 GET 请求
export const GET = async (
  req: NextRequest,
  context: {
    // 这里的 ID 对应了文件夹的名称
    params: Promise<{ id: string }>;
  },
) => {
  // 获取路径上的动态ID
  // 这里需要注意, 需要异步获取
  const { id } = await context.params;

  return NextResponse.json({
    msg: "查询成功",
    data: {
      id,
    },
  });
};

// 模拟 POST 请求
export const POST = async (req: NextRequest) => {
  // 建议使用 try 包裹, 规范错误的返回类型
  try {
    const body = await req.json();

    // 解析数据
    const { username } = body;

    // 操作数据库巴拉巴拉
    return NextResponse.json({
      message: "用户创建成功",
      data: { username },
    });
  } catch (e) {
    console.error(e);
    return NextResponse.json(
      {
        message: "解析参数失败, 请重试",
      },
      // 可以自定义返回的响应码
      { status: 400 },
    );
  }
};
```
