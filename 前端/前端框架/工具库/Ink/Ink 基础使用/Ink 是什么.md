## 为什么需要它

如果没有 Ink，我们在终端中需要绘制一个进度条的话，需要做：

1. 手动拼颜色，使用 ANSI Escape Code 的控制字符来控制。
2. 手动计算位置，终端只有一行一行往下打印的能力，如果需要构建进度，则需要计算需要输出多少个空格。
3. 手动刷新，进度变化以后，我们不能直接重新输出一行，而是需要回退光标，覆盖打印。

例如下面的这样的代码：

```python
import sys
import time

ESC = "\033"
LOADING_FRAMES = ["⠋", "⠙", "⠹", "⠸", "⠼", "⠴", "⠦", "⠧", "⠇", "⠏"]


def write(s):
    sys.stdout.write(s)
    sys.stdout.flush()


if __name__ == "__main__":
    # 2s 等待 0.1 间隔，需要20次
    for i in range(20):
        # 注意， \r 不是转义字符，他们自己就是控制字符
        write(
            "\r" + LOADING_FRAMES[i % len(LOADING_FRAMES)] + " 思考中..." + ESC + "[K"
        )
        time.sleep(0.1)
    # ESC + "[K" 的意思是：从光标当前位置，把这一行剩下的内容全部删掉
    write("\r" + "✓ 完成" + ESC + "[K")
    print("\n")
```

虽然是 Python 的代码，但是意思还是很明确的：我们不想要手动操作底层的字符，只是想要描述当前状态下，页面长什么样子，剩下的交给框架。其实类比 React，我们不想要操作 DOM，只是想要设计页面。

## 它是什么

Ink 是一个 React 渲染器。

这句话的意思就是，React 的所有特性都被支持，包括 useState，useEffect，组件，props，全都可以正常使用。

因为 React 的核心本身和渲染到哪里是分开的，所以我们完全可以像写 CSS 一样定制位置和各种属性。

## 最小的一段 Ink 代码

写一段最简单的代码：（这个可以暂时不用写，因为肯定不知道怎么运行）

```jsx
import React from "react";
import { render, Text } from "ink";

// 创建一个普通的 React 组件
const Hello = () => <Text color="green">你好，Ink！</Text>;

// 渲染组件
render(<Hello />);
```

只要运行，终端就会输出一个绿色的文本了，这里我们暂时不知道怎么运行，后面再说。

## 对比浏览器的 React

直接上一个表格进行对比：

|属性|浏览器里的 React|Ink|
| --------| ----------------------| -----------------------------|
|渲染器|`react-dom`|`ink`|
|布局引擎|浏览器自带的 CSS 引擎|Yoga（只实现了 Flexbox 子集）|
|基本积木|`<div>` 等 HTML 标签|只有 `<Box>`​ 和 `<Text>`|
|输出|DOM 节点|终端里的字符 + ANSI 颜色码|
|单位|px、em、% 等|字符格（一个等宽字符的宽度）|
|状态管理|useState、useEffect...|完全一样，原样可用|

一定注意，学习 Ink 不需要重新学习 React，需要学的只是多出来的这些组件和 Hook。
