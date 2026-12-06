## Hooks 存在哪里

每个函数组件对应的 Fiber 节点上，有一个 `memoizedState` 属性，它存储了一条 Hook 链表。

```mermaid
flowchart LR
    F["FiberNode.memoizedState"]

    H1["Hook (useState)memoizedState:{ count: 0 }"]
    H2["Hook (useEffect)memoizedState:{ deps: [...] }"]
    H3["Hook (useRef)memoizedState:{ current: .. }"]

    F --> H1
    H1 --> H2
    H2 --> H3
```

## 为什么 Hook 不能放在条件里面

我们使用 React 的时候都知道，Hook 是不能写在 if else 里面的，这是因为 React 通过链表顺序来对应 Hook，第一次渲染建立链表，后续渲染按照顺序读取。

如果我们写在条件里面，则会出现下面的问题：

```mermaid
flowchart TB
    subgraph render1["（someCondition = true）"]
        direction LR
        R1H1["🔵 Hook #1：useState(0)"] --> R1H2["🔵 Hook #2：useState('')"]
    end

    subgraph render2["（someCondition = false）"]
        direction LR
        R2H1["🔴 Hook #1：useState('')"] -.- R2E["⚠️ React 以为这是 useState(0)，状态错乱！"]
    end

    render1 -- "someCondition 变为 false，中间的 Hook 被跳过" --> render2
```

规则的本质就是：保证每次渲染的时候，Hooks 链表的顺序完全一致。

## useState 工作原理

直接上一段代码吧：

```js
// 首次渲染：mount 阶段
function mountState(initialState) {
  const hook = {
    memoizedState: initialState,  // 当前状态
    queue: { pending: null },     // 更新队列
    next: null                    // 指向下一个 Hook
  }
  // 挂到 Fiber 的 memoizedState 链表上
  appendToHookList(hook)

  const dispatch = (action) => {
    // 把更新加入队列，触发重新渲染
    enqueueUpdate(hook.queue, action)
    scheduleUpdateOnFiber(currentFiber)
  }

  return [hook.memoizedState, dispatch]
}

// 后续渲染：update 阶段
function updateState() {
  const hook = getNextHook()  // 从链表取下一个 Hook

  // 处理队列中所有的更新
  let newState = hook.memoizedState
  let update = hook.queue.pending
  while (update) {
    newState = update.action(newState)  // 执行更新
    update = update.next
  }

  hook.memoizedState = newState
  return [newState, hook.queue.dispatch]
}
```
