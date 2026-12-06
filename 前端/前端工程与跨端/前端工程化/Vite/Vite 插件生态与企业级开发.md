Vite 之所以强大，是因为它十分的轻量；绝大部分的功能都是通过插件实现的。

比如脚手架创建的 Vue 或者 React 项目，查看配置文件的时候，总是可以看到 `plugins: [vuejs()]` 这样的写法。

## Rollup 插件体系与 Vite 的双引擎架构

Vite 在开发环境中使用 Esbuild 处理依赖，使用自研的 Dev Server 拦截请求；但在生产环境打包的时候，它使用的是 Rollup。

但是，这不代表我们需要写两套插件，因为 Vite 的开发环境模拟了 Rollup 的插件行为，这意味着绝大多数 Rollup 插件都可以直接在 Vite 中 **一次编写，两处运行**

如果需要写插件，必须熟悉三个最核心的钩子，他们按照顺序执行，构成了前端编译的生命周期：

1. `resolveId(id, importer)`
   1. 拦截模块的导入路径，交给 Vite，寻找可以解析路径的插件
   2. 可以用来实现路径别名、虚拟模块
2. `load(id)`
   1. 根据上面解析出的 id（绝对路径），读取文件内容
   2. 如果这是一个真实文件，那么默认的插件会使用 `fs.readFile` 读取；如果是自定义的虚拟模块，则可以直接 return 一段由 JS 拼接得到的字符串代码
3. `transform(code, id)`
   1. 核心部分，拿到源码字符串或者 AST，进行修改、转换，然后返回新的代码
   2. 比如把 `.vue`​ 编译为 `.js`，把 ES6 降级为 ES5，或者向代码注入全局变量

> 比如说，这里我们有一个虚拟模块，则可以在 resolveId 这一步，判断引入的虚拟模块，然后直接使用自定义的方法进行引入，而不是让 Vite 再去找真实的模块。

## Vite 独有钩子

上面的几个钩子都是通用的钩子，继承自 Rollup，但是 Vite 作为一个上层建筑，为了实现快速的 Dev Server 和 HTML 处理，它自己增加了几个独有钩子。

重点有四个钩子：

1. `config(userConfig, env)`:
   1. 在 Vite 解析完所有的配置文件之前运行，可以用它来修改或者合并用户的配置
   2. 假设要写一个供全公司使用的内部 Vite 插件，可以在这里强行塞入公司统一的 alias 别名或者 proxy 代理，让开发者无感
2. `configureServer(server)`:
   1. 拿到 Vite 内置的 Connect 开发服务器实例
   2. 可以用来添加自定义的中间件，比如拦截某个特定的 API 请求，使用 Mock 等等
3. `transformIndexHtml(html)`:
   1. 专门用来转换 `index.html` 的内容
   2. 可以用来动态修改 `<title>` 以及其他的 HTML 操作
4. `handleHotUpdate({ file, server, modules })`:
   1. 自定义 HMR 处理逻辑
   2. 如果 Vite 默认的热更新无法满足，那么可以在这里进行介入

## 实战：全链路 Vite 插件

我们来手写一个工具箱插件：`vite-plugin-enterprise-toolbox`。

这里直接创建一个 `vite-plugin-enterprise-toolbox.js`，代码如下：

```ts
import type { Plugin, ResolvedConfig } from "vite";

// 插件接收的选项参数类型
export interface EnterpriseToolboxOptions {
  version?: string;
}

// 假设有这样的虚拟模块名称 后面调用
const VIRTUAL_MODULE_ID = "virtual:app-info";
const RESOLVED_VIRTUAL_MODULE_ID = "\0" + VIRTUAL_MODULE_ID;

export default function enterpriseToolboxPlugin(
  options: EnterpriseToolboxOptions = {},
): Plugin {
  // 储存Vite的最终配置状态
  let viteConfig: ResolvedConfig;
  const version = options.version || "1.0.0";

  return {
    // 必要的插件名称
    name: "vite-plugin-enterprise-tollbox",
    // 控制插件执行顺序 默认在中间
    enforce: "pre",

    // NOTE Vite 独有钩子
    configResolved(resolvedConfig) {
      viteConfig = resolvedConfig;
    },

    transformIndexHtml(html) {
      // 根据当前环境判断是否执行一些代码
      if (viteConfig.command === "build") {
        return html.replace(
          "<head>",
          `<head>\n    <meta name="app-version" content="v${version}">`,
        );
      }

      return html;
    },

    configureServer(server) {
      // 自定义中间件 比如请求某个地址
      server.middlewares.use((req, res, next) => {
        if (req.url === "/api/health") {
          res.setHeader("Content-Type", "application/json");
          res.end(JSON.stringify({ status: "OK" }));
        } else {
          next();
        }
      });
    },

    // NOTE Rollup 通用钩子

    resolveId(id) {
      if (id === VIRTUAL_MODULE_ID) {
        return RESOLVED_VIRTUAL_MODULE_ID;
      }
    },

    load(id) {
      if (id === RESOLVED_VIRTUAL_MODULE_ID) {
        const buildTime = new Date().toLocaleString();
        return `export default { version: "${version}", buildTime: "${buildTime}" };`;
      }
    },

    transform(code, id) {
      // 移除所有的consolelog
      if (viteConfig.command === "build" && /\.(ts|js|vue|tsx|jsx)$/.test(id)) {
        const transformedCode = code.replace(/console\.log\(.*?\);?/g, "");
        return {
          code: transformedCode,
          map: null,
        };
      }
    },
  };
}
```

这个代码用到了以上几乎所有的钩子，可以研究一下。

> 这里一定要按照文件名（id）进行过滤，是因为，一旦普通的资源文件，中间出现了类似的字符串，则可能导致文件损坏，因为 Vite 眼中一切皆模块，图片也不例外。
