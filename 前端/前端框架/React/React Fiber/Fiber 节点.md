理解了为什么，我们就来看看 Fiber 是如何实现可中断遍历的。

## Fiber 节点是什么

每一个 React 组件或元素，在 Fiber 架构下都对应了一个 Fiber 节点，也叫做 FiberNode。

它本质上是一个 JS 对象，包含了组件的所有信息：

```js
// 简化版 FiberNode 结构
const FiberNode = {
  // === 组件信息 ===
  type: 'div',           // 组件类型（函数组件、类组件、原生标签）
  key: null,             // diff 用的 key
  stateNode: domNode,    // 对应的真实 DOM 节点 / 组件实例

  // === 链表指针（核心！）===
  return: parentFiber,   // 指向父节点
  child: childFiber,     // 指向第一个子节点
  sibling: siblingFiber, // 指向右边的兄弟节点

  // === 状态与更新 ===
  pendingProps: {},      // 新的 props
  memoizedProps: {},     // 上次渲染的 props
  memoizedState: {},     // 上次渲染的 state（Hooks 链表也在这里！）
  updateQueue: [],       // 待处理的更新队列

  // === 副作用 ===
  flags: 0b000,          // 标记：需要插入/更新/删除
  subtreeFlags: 0b000,   // 子树的副作用标记

  // === 调度 ===
  lanes: 0,              // 优先级（取代旧的 expirationTime）
  alternate: fiber,      // 指向另一棵树的对应节点（双缓冲关键！）
}
```

## 三个指针构成链表树

最关键的是 `return | child | sibling` 三个指针。

三个指针的指向为：

- child 指向子节点
- return 指向父节点
- sibling 指向兄弟节点

假设有这样的一个组件树：

```jsx
<App>
  <Header />
  <Main>
    <List />
    <Footer />
  </Main>
</App>
```

那么对应的 Fiber 链表结构为：

```mermaid
graph LR
a[App] --child--> b[Header]
b --sibling--> c[Main]
c --child--> d[List]
d --sibling--> e[Footer]

b --return--> a
c --return--> a
d --return--> c
e --return--> c
```

所有节点的 return 都指向了父节点。

## 为什么链表可以中断而递归不行

因为对于递归，执行状态保存在 JS 调用栈里，我们无法保存一个调用栈，然后去做别的事情。

但是对于链表，我们处理到哪个 Fiber 节点，只需要一个变量就可以记录，然后随时都可以停下来，下次从这个指针继续。

```js
let workInProgress = null  // 全局变量，记录"进度"

function workLoop() {
  while (workInProgress !== null) {
    // 检查是否还有剩余时间
    if (shouldYield()) {
      break  // 暂停！把控制权还给浏览器
    }
    workInProgress = performUnitOfWork(workInProgress)
  }
}

// 浏览器空闲时继续
requestIdleCallback(workLoop)
```

这就是 Fiber 可以中断的本质：==用堆内存中的链表指针替代了 JS 调用栈==。

## Fiber 的遍历顺序

Fiber 走的是 DFS 深度优先遍历，即先深度处理，再回溯。

对于上面的示例代码的遍历顺序为：

1. App (beginWork)
2. Header (beginWork → completeWork，因为没有子节点)
3. Main (beginWork)
4. List (beginWork → completeWork)
5. Footer (beginWork → completeWork)
6. Main (completeWork)
7. App (completeWork)

每个节点都有两个处理阶段：

- beginWork：处理这个节点（创建子 Fiber、比较新旧 props）
- completeWork：节点的子树都处理完了，收集副作用、创建 DOM

```js
function performUnitOfWork(fiber) {
  // 处理当前节点
  beginWork(fiber)

  // 如果有子节点，下一个工作单元是子节点
  if (fiber.child) return fiber.child

  // 没有子节点，完成当前节点，然后看兄弟
  let current = fiber
  while (current) {
    completeWork(current)
    if (current.sibling) return current.sibling  // 去处理兄弟
    current = current.return  // 回到父节点
  }
}
```
