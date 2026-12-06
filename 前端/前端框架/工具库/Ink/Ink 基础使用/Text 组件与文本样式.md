## 为什么从 Text 讲起

上一讲，我们已经将文字展示出来了，但是我们似乎仅仅修改了 color，而真实的命令行界面，文字有粗细，背景色，变暗的提示，超长了换不换行等等。这些都是靠 Text 的属性控制的。

另外前面也说过，终端里所有文字都必须包裹在 Text 内，所以 Text 也是日常用的最多的组件。

## 它是什么

`<Text>` 不负责布局，他只负责一件事情：这段文本长什么样子。

所有的样式都是 props，例如：

```tsx
import React from 'react';
import {Text} from 'ink';

type Props = {};

export default function App({}: Props) {
  return (
    <>
      <Text color={'green'}>我是绿色</Text>
      <Text backgroundColor={'white'} color={'black'}>
        白底黑字
      </Text>
      <Text color="#ff8800">十六进制橙色</Text>
      <Text bold>粗体</Text>
      <Text italic>斜体</Text>
      <Text underline>下划线</Text>
      <Text strikethrough>被划掉了</Text>
      <Text dimColor>提示文本 暗一些</Text>
      <Text inverse>前景背景反转</Text>
      <Text color={'blue'} dimColor italic bold>
        属性是可以叠加的
      </Text>
    </>
  );
}
```

这些属性可以随便叠加，他们的都是布尔或者字符串，所以也是非常的自由。

输出如下：

![image](../../../../../_attachments/image-20260613145441-7by0qcr.png)

## 颜色的原理

Ink 底层的对于颜色的处理来自于 Chalk 这个库，所以 chalk 支持的语法 Ink 也全部支持，这意味着我们有三种写颜色的方式：

```tsx
export default function App({}: Props) {
  return (
    <>
      <Text color={'blueBright'}>关键字颜色</Text>
      <Text color={'#005cc5'}>十六进制</Text>
      <Text color={'rgb(232, 131, 136)'}>RGB</Text>
    </>
  );
}
```

同理，背景颜色也是一样的。

这里需要注意一些东西：终端的颜色最终是用 ANSI 控制码实现的，不同的终端对颜色的支持程度不一样，老旧或者是受限的终端可能只支持 16 种基础颜色，相近的颜色可能就看不出来区别了。当然，chalk 会自动的做这种降级检测，所以不需要手动判断。无论如何，心里还是需要知道：我们写的精准颜色不保证每个终端都能够原样显示。

## dimColor 与 inverse

这两个容易被忽略，我们如果想要做一个提示信息，可能会优先想到，弄一个稍微深一些的灰色；但是实际上我们应该使用 `dimColor`，而不是手动的去选择颜色。

另外就是选中文本后的高亮效果，我们同样不需要计算之类的，直接使用 `inverse` 对调背景和前景色，就是高亮效果了。

## 文字换行 wrap

终端或者容器的宽度有限，一行放不下的文字会自动换行；如果我们不想要换行，而是类似于截断显示省略号的效果，就需要使用 wrap 属性了。这个属性默认是 wrap，自动折行为多行，也可以设置为其他的系列：

```tsx
export default function App({}: Props) {
  return (
    <>
      <Box width={7} flexDirection="column">
        {/* 后面省略号 */}
        <Text wrap="truncate-end">Hello World</Text>
        {/* 前面省略号 */}
        <Text wrap="truncate-start">Hello World</Text>
        {/* 中间省略号 */}
        <Text wrap="truncate-middle">Hello World</Text>
      </Box>
    </>
  );
}
```

输出的时候就这样了：

```txt
Hello …
… World
Hel…rld
```

这里的 Box 仅仅是暂时用来演示限制宽度用的，后面会说。
