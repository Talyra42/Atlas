如果说前面是在讨论如何跑得快（极致的开发体验），那么 SSR 就是在讨论如何首屏快和 SEO 好。

Vite 对 SSR 的支持是它能够孕育出 Nuxt3、Astro 等现代元框架的核心原因。

传统的 SPA 是把一堆 JS 交给浏览器，让浏览器去渲染出 DOM；而 SSR 则是让 Node.js 服务器先把组件运行一遍，直接把拼接好的 HTML 字符串发送给浏览器，浏览器直接通过加载 JS 来激活交互。

## Vite SSR 核心 API

开发环境下，Vite 并不是以一个独立服务器的身份运行，而是作为中间件嵌入到自己的服务中。

Vite 提供了三个 API 来支撑整个 SSR 工作流，这里提供一个 Express 集成的伪代码：

```ts
import express from "express";
import { createServer as createViteServer } from "vite";

async function createServer() {
  const app = express();

  // 1. 以中间件模式创建 Vite 服务
  const vite = await createViteServer({
    server: { middlewareMode: true }, // 关键配置：交出 HTTP 服务器的控制权
    appType: "custom", // 告诉 Vite 不要自己处理 index.html
  });

  app.use(vite.middlewares);

  // 拦截所有请求，交由 SSR 处理
  app.use("*", async (req, res) => {
    try {
      const url = req.originalUrl;

      // 1. 读取 index.html 模板
      let template = fs.readFileSync("index.html", "utf-8");

      // 魔法 API 1: transformIndexHtml
      // 作用：注入 Vite 的 HMR 客户端脚本，并应用 HTML 相关的 Vite 插件
      template = await vite.transformIndexHtml(url, template);

      // 魔法 API 2: ssrLoadModule (SSR 的绝对核心)
      // 作用：拦截对服务端入口文件的请求，使用 Vite 的插件流水线把它编译成 Node.js 能直接运行的 CommonJS/ESM 代码，并在 Node 环境中实例化它。
      const { render } = await vite.ssrLoadModule("/src/entry-server.js");

      // 3. 调用框架（Vue/React）的 render 函数，生成 HTML 字符串
      const appHtml = await render(url);

      // 4. 将生成的组件 HTML 替换到模板的占位符中
      const html = template.replace("", appHtml);

      res.status(200).set({ "Content-Type": "text/html" }).end(html);
    } catch (e) {
      // 魔法 API 3: ssrFixStacktrace
      // 作用：因为代码被 Vite 编译过，报错时的行号会对不上。这个 API 能把错误堆栈映射回你真实的源码。
      vite.ssrFixStacktrace(e);
      res.status(500).end(e.message);
    }
  });

  app.listen(5173);
}
```

可以说，`ssrLoadModule` 是 Vite SSR 的灵魂，它复用了 ModuleGraph 和插件流水线，不管服务端入口写了什么，都可以在内存中实时编译并且交给 Node.js 执行。

## 模块预加载与 Manifest 清单

开发环境没关系，但是生产环境肯定不能这样，因为我们需要执行两次构建：

1. Client Build：构建出给浏览器用的 JS、CSS
2. Server Build：构建出给 Node.js 用的 SSR 产物

这会导致按需加载时的样式闪烁和网络瀑布流问题。

> 例如：访问 About.vue，浏览器得到 HTML，然后需要加载 JS；但是 JS 里面又引入了别的东西，然后再去拉取别的东西，这太麻烦了。

Vite 通过 SSR Manifest 构建清单和模块预加载完美解决了这个问题。

这里的运行机制如下：

1. 生成 Manifest：执行 Client Build 的时候，加上 `--ssrManifest`​ 参数，则 Vite 会生成一个 `ssr-manifest.json` 文件（记录了源码文件最终被打包成什么，以及提取出了什么 CSS）
2. 收集依赖：在 Node.js 在服务端运行框架的 render 函数时，SSR 上下文记录本次渲染用到了什么组件
3. 注入 Preload 标签：拿到组件列表后，Node.js 去查询 `ssr-manifest.json`​，找到组件对应的 JS 和 CSS 文件名；在把 HTML 发送给浏览器之前，先以 `<link>` ​标签的形式，把这些资源插入 HTML 的 `<head>` 中。

这样就实现了真正的首屏秒开。
