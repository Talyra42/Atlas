## 流行的开源 React UI 组件库

### 引言

我们如果所有的样式都自己写, 会非常的麻烦, 这是我们显然不想要的. 所以, 我们可以使用一些别人已经写好的组件库.

比如我们自己写的 Header, 我们自己的样式可能无法做到非常的好看, 那么有没有能够直接使用的 Header 库呢? 有. 前端有很多的 UI 组件库, 任何语言几乎都是有的.

在国外, 可以使用 `material-ui`​, 很多的组件都是封装好的, 开箱即用; 在国内则可以使用 `ant-design` 组件库, 来源于蚂蚁金服, 用的还是非常多的. 我们就主要研究国内的这个.

```cardlink
url: https://ant-design.antgroup.com/
title: "Ant Design - The world's second most popular React UI framework"
description: "An enterprise-class UI design language and React UI library with a set of high-quality React components, one of best React UI library for enterprises"
host: ant-design.antgroup.com
image: https://gw.alipayobjects.com/zos/rmsportal/rlpTLlbMzTNYuZGGCVYM.png
```

### antd 的基本使用

默认的按钮样式长这个样子:

![|182](../../../../_attachments/Pasted%20image%2020250515225538-20260208235616-1t83qtb.png)

虽然不好看, 但至少能用. 我们不妨看看 antd 的这个组件库中的按钮; 首先安装:

```bash
npm install antd --save
```

我们想要添加按钮, 就在官方找到想要的样子, 并且点击按钮查看代码:

![](../../../../_attachments/Pasted%20image%2020250515230049-20260208235616-53tl32l.png)

这里就已经可以知道这个组件怎么使用了, 不妨直接拿过来看看.

```jsx
// 引入antd
import {Button} from 'antd'

function App() {
    return (
        <>
            <button>这是一个普通的按钮</button>
            <Button type={"primary"}>这是高级一些的按钮</Button>
        </>
    )
}

export default App
```

![|350](../../../../_attachments/Pasted%20image%2020250515230432-20260208235616-0no6wy6.png)

效果已经完全不一样了!

---

无论如何, 只需要**阅读官方文档**后再次使用即可.
