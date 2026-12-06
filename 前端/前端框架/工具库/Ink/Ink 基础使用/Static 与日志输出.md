## 为什么需要它

假设我们在写一个下载工具，它需要滚动打印每个下载完成的文件，可能有成百上千行，同时在底部显示一个实时刷新的进度条。

按照目前学的，我们可能会直接把所有的文件都放到一个数组里面，然后 map 一堆的 `<Text>`：

```tsx
{logs.map((line, i) => <Text key={i}>{line}</Text>)}
<Text>进度 {percent}%</Text>
```

但是如果我们真的这么做了，那么界面就会疯狂闪烁，越来越卡。

这是因为状态一边，Ink 就需要重写渲染，那么重新渲染在终端中意味着什么呢？Ink 每次更新，都是把上一帧的输出整个擦除，然后再把当前整棵树重新画一遍。它没有只改变某行的能力，终端做不到精确局部更新。

所以我们需要知道：会变的东西和不会变的东西，渲染成本完全不同，但是默认他们会被统一重新绘制，为了进行区分，我们需要引入 `<Static>`。

## 它是什么

`<Static>` 就是为了这个问题设计的，传递给 Static 的内容，只会被写入终端一次，之后永远不会重绘。他把这些行固化进了终端的真实滚动历史里，放在所有动态输出的上方。

## 使用案例

Static 用 prop 的写法，接收一个 items 的数组和一个渲染函数：

```tsx
import React, {useEffect, useState} from 'react';
import {Box, Static, Text} from 'ink';

type Task = {id: number; title: string};

export default function App() {
  const [completed, setCompleted] = useState<Task[]>([]);
  const [current, setCurrent] = useState(0);

  useEffect(() => {
    let timer = setInterval(() => {
      setCurrent(prev => {
        const next = prev + 1;
        setCompleted(list => [...list, {id: next, title: `文件 ${next}.zip`}]);
        if (next >= 50) clearInterval(timer);
        return next;
      });
    }, 200);

    return () => clearInterval(timer);
  }, []);

  return (
    <>
      {/* 已完成部分 */}
      <Static items={completed}>
        {task => (
          <Box key={task.id}>
            <Text color={'green'}>✔ </Text>
            <Text>{task.title}</Text>
          </Box>
        )}
      </Static>

      {/* 动态部分 */}
      <Box>
        <Text color={'cyan'}>下载中... {current} / 50</Text>
      </Box>
    </>
  );
}
```

展示效果如下：

![Peek 2026-06-13 20-43](../../../../../_attachments/Peek%202026-06-13%2020-43-20260613204339-ako26cu.gif)

上面的内容一行一行走，完全不会闪烁，底部的进度文字实时刷新。

Ink 怎么知道该画哪些呢？它检测 items 数组里新增的元素，只把新增的渲染一次写出去，写过的是不动的。所以我们尽管往数组追加元素就好，他会自动处理。

## 硬性规则

`<Static>` 也有几个不能违反的规则，否则行为会异常：

|规则|原因|
| ------------------------| ----------------------------------------|
|整棵树最多一个 Static|它的输出是全局固化在最上面的，多个会打架|
|每个 item 必须有唯一 key|和 React 的列表一样，靠 key 区分新旧|
|固化后的内容不能再改|已经写入终端历史了，物理上无法回去改|
|Static 永远渲染在最上方|不管放在 JSX 的哪里，都是渲染在顶部|
|别把动态 UI 放入 Static|放进去以后，不管是不是动态，都不会更新了|

## 普通列表 vs Static

直接上对比吧：

||map 成 `<Text>`|`<Static>`|
| ----------------| ----------------------| --------------------------|
|每次重绘|全部行都重绘|只渲染新增一次|
|行数很多时|闪烁、卡顿|稳定、流畅|
|能否滚动查看历史|不能|能|
|能否事后修改|能|不能|
|适用场景|行数少，频繁变动的内容|大量，只追加，不再变的内容|
