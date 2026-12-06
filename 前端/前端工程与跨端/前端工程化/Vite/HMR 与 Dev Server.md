这是面试中区分普通开发者和高级前端工程师的深水区。

## Dev Server 启动流程

与 Webpack 的先打包再启动服务不同，Vite 是先启动服务，再按需编译。Vite 底层使用了 connect 这个轻量级的 Node.js 中间件框架处理 HTTP 请求。

核心的启动流程，也就是 `createServer` 函数为：

1. 解析配置：合并用户配置、环境变量、默认配置等等
2. 初始化核心实例
   - 创建 `httpServer`
   - 创建 `WebSocket` 服务（浏览器通信，发送 HMR 信号）
   - 创建 `FS Watcher`（底层使用 chokidar 监听文件变化）
   - 初始化 `ModuleGraph`（模块依赖图）
3. 挂载中间件：Vite 的核心逻辑都在中间件里面

---

核心中间件中：

- `corsMiddleware | proxyMiddleware` 处理跨域和请求代理
- `transformMiddleware` 拦截浏览器的 ES Module 请求，调用 Rollup 插件钩子对文件进行编译，然后把结果返回给浏览器
- `staticMiddleware` 处理静态资源
- `spaFallbackMiddleware` 处理单页应用的路由 history 模式回退

---

这里的源码可以简单的抽象为下面这些代码：

```ts
import connect from 'connect';
import http from 'http';

export async function createServer() {
  const app = connect();

  // 1. 核心：Transform 中间件 (拦截文件请求并实时编译)
  app.use(async (req, res, next) => {
    // 假设请求的是一个 Vue 文件或 JS 文件
    if (req.url.endsWith('.js') || req.url.endsWith('.vue')) {
      const url = req.url;

      // 读取源码
      const sourceCode = await fs.readFile(getFilePath(url), 'utf-8');

      // 调用 Rollup 插件进行转换 (例如把 Vue 编译成普通 JS)
      const transformedCode = await transform(sourceCode, url);

      // 返回给浏览器
      res.setHeader('Content-Type', 'application/javascript');
      res.end(transformedCode);
    } else {
      // 静态资源等交由下一个中间件处理
      next();
    }
  });

  // 2. 创建 WebSocket 服务 (用于发 HMR 消息)
  const ws = createWebSocketServer(httpServer);

  const server = http.createServer(app);
  server.listen(3000);
}
```

## 模块依赖图的构建与状态维护

为了实现精准的 HMR，Vite 必须知道项目中所有文件的依赖关系。这就是 ModuleGraph 类的作用。

其中的一个节点 `ModuleNode`：

- `id`：模块的绝对路径
- `url`：浏览器请求该模块的 URL
- `importers`：一个 Set 集合，记录哪些模块引入了当前模块（父节点）
- `importedModules`：一个 Set 集合，记录当前模块引入了哪些模块（子节点）
- `transformResult`：缓存该模块上一次的编译结果（提升性能）
- `lastHMRTimestamp`：上次热更新的时间戳（附加在 URL 后面强制浏览器更新缓存）

---

当 `transformMiddleware`​ 处理一个文件请求时，Vite 的内部插件会扫描该文件中的 `import` 语句。

1. 发现了一个 import 语句：`import A from './A.js'`
2. 在 ModuleGraph 中创建/获取 A 模块的 `ModuleNode`
3. 将当前模块加入 A 的 `importers`​，将 A 加入当前模块的 `importedModules`
4. 随着浏览器不断请求，这个依赖图就构建起来了

## 基于 WS 的 HMR 更新边界传播算法

我们在编辑器中保存一个文件，Vite 是如何做到仅仅更新这个小部分，而不刷新整个页面的呢？

这就需要依赖 HMR 传播算法。

核心源码逻辑：

1. 监听触发：chokidar 监听到文件被修改
2. 节点失效：在 ModuleGraph 中找到对应的 ModuleNode，清空它的 transformResult 缓存，并更新 lastHMRTimestamp
3. 寻找更新边界：
   - Vite 会顺着节点的 importers 向上回溯
   - 如果回溯到了一个边界（Boundary：如果一个模块的代码中包含 `import.meta.hot.accept()`，则他就是一个 Boundary），传播停止，Vite 记录下来这个模块需要被更新
   - 如果一直向上，回溯到了跟模块，说明无法局部更新，Vite 会触发整页刷新。
4. 发送 WS 消息：Vite Dev Server 通过 WebSocket 向浏览器发送一个 JSON 消息
5. 浏览器中注入的 `@vite/client`​ 接收消息，发现需要更新某个模块。它会动态的通过 `import()` 发起一个新的请求来获取该模块的新代码（URL 带上新的时间戳），并执行更新回调

---

HMR 的核心就是一个多叉树的向上深度优先遍历，遇到 accept 就停止并记录；遇到根节点就抛弃局部更新，直接 Full Reload。

抽象代码为：

```ts
/**
 * 寻找 HMR 边界的核心算法
 * @param {ModuleNode} node - 当前被修改的模块节点
 * @param {Set} boundaries - 用于收集需要更新的边界节点
 * @returns {boolean} - 是否需要整页刷新 (Full Reload)
 */
function propagateUpdate(node, boundaries = new Set()) {
  // 1. 如果当前模块自己就能处理热更新（比如 Vue 文件默认会被注入 accept）
  if (node.isSelfAccepting) {
    boundaries.add(node);
    return false; // 找到了边界，不需要再往上冒泡了，也不需要整页刷新
  }

  // 2. 如果没有父节点引用它了 (到了没有 accept 的入口文件 main.js)
  if (node.importers.size === 0) {
    return true; // 走到死胡同了，返回 true 触发整页刷新
  }

  let hasDeadEnd = false; // 是否有死胡同

  // 3. 递归向上寻找父节点
  for (const importer of node.importers) {

    // 如果父节点说："我能处理子节点的变化" (对应 import.meta.hot.accept('./xxx.js'))
    if (importer.acceptedHmrDeps.has(node)) {
      boundaries.add(importer); // 父节点作为更新边界
      continue;
    }

    // 继续向上冒泡递归
    if (propagateUpdate(importer, boundaries)) {
      hasDeadEnd = true; // 只要有一条链路找不到边界，就必须刷新
    }
  }

  return hasDeadEnd;
}

// Watcher 监听到文件变化后的主逻辑
fsWatcher.on('change', (file) => {
  const node = moduleGraph.getModuleById(file);
  const boundaries = new Set();
  const needsReload = propagateUpdate(node, boundaries);

  if (needsReload) {
    ws.send({ type: 'full-reload' }); // 通知浏览器整页刷新
  } else {
    ws.send({
      type: 'update',
      updates: Array.from(boundaries).map(b => ({ url: b.url }))
    }); // 通知浏览器拉取新模块替换
  }
});
```
