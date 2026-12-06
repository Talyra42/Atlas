## 使用脚手架创建 react 应用

### 什么是脚手架

如果在现实中, 就是工人干活的东西, 给工人提供了更加安全的环境, 以及更为方便的各种工具.

在编程中, 脚手架就是让我们更快速的创建一个基于某个库的基本框架; 我们直接使用官方打造好的脚手架即可.

### 使用脚手架

官方推荐, 我们直接使用如下代码, 即可创建一个 React App 出来.

首先切换到想要创建项目的目录, 然后输入如下命令, 即可创建一个名称叫做 `my-app` 的项目.

```bash
npm create vite@latest my-app -- --template react
```

> 注意, 考虑到 create-react-app 逐步弃用, 这里开始我使用 vite 进行代替.

随后, 根据提示安装依赖即可: `npm install`.

安装后, 即可启动项目, 在浏览器中看到这样的内容: `npm run dev`

![image](../../../../_attachments/image-20250512232013-p5jyi75.png)

目前为止, 已经通过脚手架创建了一个最简单的项目!

### 熟悉文件

![image](../../../../_attachments/image-20250512232301-gc4yb1j.png)

查看文件树, 发现这些文件.

其中, 最重要的其实就是 `src` 目录, 也就是代码目录, 就是我们写代码的地方.

不妨看看 `App.jsx` , 改一改内容:

|内容|显示|
| ------------------------------------------------------| ------------------------------------------------------|
|![image](../../../../_attachments/image-20250512232451-iws7id0.png)|![image](../../../../_attachments/image-20250512232504-73cociy.png)|

直接保存, 发现已经可以成功渲染了!

上面目录的前两个文件夹就不再过多赘述, 从 public 开始进行介绍.

- public 静态资源文件夹
  - favicon.icon 网站图标
  - ... 一系列的静态资源文件
- src
  - App.jsx App 组件, 使用默认暴露, 暴露出去方便调用 <u>这里的 App 就是一切子组件的根组件</u>
  - App.css App 组件对应的 css 样式文件
  - index.css 通用型的 css 文件, 大家通用
  - main.jsx 程序的入口默认使用了 React 的严格模式, 方便进行代码校验
- index.html 主页面 <u>这里需要注意, 页面只有一个! 我们写的是 SPA 应用, 没有那么多的 html 文件.</u>

删除没什么用处的代码, 仅仅保留空项目, 文件如下:

![image](../../../../_attachments/image-20250512234029-8ysi5sb.png)

## Hello 组件

### 定义组件

一个组件就是一个单独的 jsx 文件, 文件名就是组件名, 这是命名规范. 这里创建一个 `Hello.jsx` 组件, 用类的形式来写:

```jsx
import React from "react";
import {Component} from "react";

class Hello extends Component {
    render() {
        return (
            <>
                <h2>Hello World!</h2>
            </>
        );
    }
}

// 默认暴露该组件
export default Hello
```

随后, 定义好了组件, 我们在 App 中引入并且按照组件的方式使用, 即可看到效果!

```jsx
// 引入自定义组件
import Hello from "./Hello.jsx";

function App() {
    return (
        <>
            {/*调用自定义组件*/}
            <Hello/>
        </>
    )
}

export default App
```

![image](../../../../_attachments/image-20250512234907-dcxosys.png)

但是呢, 这样子所有的代码会混在一起, 不如把所有的组件放在一个单独的文件夹中.

![image](../../../../_attachments/image-20250512235008-zfke7rc.png)

### 设置 css

同理, 创建组件同名的 `css` 文件, 写入样式即可.

```jsx
// 引入样式
import "./Hello.css";

class Hello extends Component {
    render() {
        return (
            <>
                <h2 className="title">Hello World!</h2>
            </>
        );
    }
}
```

![image](../../../../_attachments/image-20250512235241-q6timlj.png)

这里的引入, 直接使用 import 即可, 不是 link 之类的东西了.

> 不过, 这里还是需要注意, 虽然放在了组件目录下, 但是组件多了还是不好管理; 所以我们可以再次新建一个组件名称的目录用来存放组件的 css 和 jsx 代码文件, 例如下面这样子:
>
> ![image](../../../../_attachments/image-20250512235434-hko13il.png)

### 使用组件

对于多个组件, 可以直接按照相同的案例进行使用:

```jsx
// 引入自定义组件
import Hello from "./components/Hello/Hello.jsx";
import Welcome from "./components/Welcome/Welcome.jsx"

function App() {
    return (
        <>
            {/*调用自定义组件*/}
            <Hello/>
            <Welcome/>
        </>
    )
}

export default App
```

![image](../../../../_attachments/image-20250513000041-mlie8lu.png)

---

另外, 如果引入的 jsx 文件是 index.jsx, 则直接引入到对应的目录即可正常访问, 可以理解为默认访问 index.

```jsx
// 对于更简单的写法
import Student from "./components/Student";

function App() {
    return (
        <>
            <Student/>
        </>
    )
}

export default App
```

![image](../../../../_attachments/image-20250513000417-mchylgv.png)

遇到这种情况, 知道就好 不要两眼一抹黑就行.

## 样式的模块化

### 为什么要做样式的模块化

想一想, 刚才写了很多的 css 文件, 他们最终都会汇总到 App.jsx 中, 显然这样子样式会出现冲突的效果. 我们并不希望这种情况发生. 所以, 我们要做样式的模块化.

### 模块化 css

首先, 我们要修改 css 的文件名, 在 css 的前面加上 `module`​, 表示是模块化的 css, 例如: `Test.module.css`.

随后代码中, 就可以使用 `import xx from yy` 的形式了, 例如 Hello 组件:

```jsx
import {Component} from "react";

// 引入样式
import hello from "./Hello.module.css"

class Hello extends Component {
    render() {
        return (
            <>
                <h2 className={hello.title}>Hello World!</h2>
            </>
        );
    }
}

// 默认暴露该组件
export default Hello
```

## 组件化编码流程

首先, 肯定得有 components 文件夹, 以及 App.jsx, 以及 index.jsx.

首先实现入口文件, 就是 index.jsx:

```jsx
import { StrictMode } from 'react'
import { createRoot } from 'react-dom/client'
import App from './App.jsx'

createRoot(document.getElementById('root')).render(
  <StrictMode>
    <App />
  </StrictMode>,
)
```

这些代码基本都是固定的, 直接写就好, 随后按照如下步骤:

1. 拆分组件: 拆分界面, 抽取组件
2. 实现静态组件: 使用组件实现静态页面效果
3. 实现动态组件:
   1. 动态显示初始化数据
      1. 数据类型
      2. 数据名称
      3. 数据保存在哪个组件‍
   2. 绑定各种事件.

至此, 按照顺序来写代码, 就可以写好一个项目了.

## 消息订阅-发布机制

### 介绍与安装库

其实兄弟组件之间通信是不需要借助父组件的, 这样子会非常的麻烦. 这里我们就需要借助消息订阅与发布了. 有很多的机制都实现了这个, 我们使用一个比较主流的: `pubsub`.

这个库的使用其实非常的简单, 首先我们需要安装这个库:

```bash
npm i pubsub-js
```

安装后, 我们可以在组件中订阅一个消息, 并且设置这个消息的对应回调函数. 语法其实非常的简单, 就是在一个 B 组件中订阅消息, 只要有其他组件, A 组件发布了这个消息, 就会调用后面的回调函数.

> [!note]
> 这里需要注意, 我们是在需要接收数据的组件中**订阅消息**, 在发送消息的组件中**发布消息**.

函数里面可以做任何事情!

### 使用案例

最简单的, 我希望 A 输入框中的数据可以直接同步到 B 输入框. 首先, 搭建框架如下:

```jsx
/* App.jsx */
class App extends Component {
    render() {
        return (
            <>
                <A/>
                <B/>
            </>
        )
    }
}
```

![|217](../../../../_attachments/Pasted%20image%2020250514191625-20260208235616-ohe3xsz.png)

既然是 B 组件接收参数, 则应当在 B 组件中订阅消息! 肯定是一挂载就进行订阅, 不妨使用生命周期钩子函数: `componentDidMount`.

```jsx
import React, {Component} from 'react';

// 引入pubsub库
import PubSub from 'pubsub-js'

class B extends Component {
    // 一挂载就订阅事件
    componentDidMount() {
        // 订阅的基本语法如下
        PubSub.subscribe('get-my-input', (_, data) => {
            console.log(data)
        })
    }

    render() {
        return (
            <div>
                <h1>这里是B组件</h1>
                <input placeholder={"这是B组件的输入框"}/>
            </div>
        );
    }
}

export default B;
```

随后, 我们在 A 组件中发布消息, 写在监听中即可:

```jsx
import React, {Component} from 'react';

import PubSub from "pubsub-js";

class A extends Component {
    changeInput = (event) => {
        console.log(event.target.value)
        // 发布消息
        PubSub.publish('get-my-input', {text: event.target.value})
    }

    render() {
        return (
            <div>
                <h1>这里是A组件</h1>
                <input onChange={this.changeInput} placeholder={"这里是A组件的输入框"}/>
            </div>
        );
    }
}

export default A;
```

回到浏览器中查看效果.

![|425](../../../../_attachments/GIF%202025-5-14%2019-25-59-20260208235616-6janoxo.gif)

数据已经在兄弟组件中获取了! 那么不妨直接改成 react 的设置 state 试试.

```jsx
// B.jsx
import React, {Component} from 'react';

// 引入pubsub库
import PubSub from "pubsub-js";

class B extends Component {
    // 设置状态对象
    state = {
        inputValue: ""
    }

    // 一挂载就订阅事件
    componentDidMount() {
        // 订阅的基本语法如下
        PubSub.subscribe('get-my-input', (_, data) => {
            this.setState({
                inputValue: data.text
            })
        })
    }

    render() {
        return (
            <div>
                <h1>这里是B组件</h1>
                <input readOnly={true} placeholder={"这是B组件的输入框"} value={this.state.inputValue}/>
            </div>
        );
    }
}

export default B;
```

回到浏览器, 效果实现了!

![|375](../../../../_attachments/GIF%202025-5-14%2019-28-58-20260208235616-qfnax4p.gif)

### 进一步扩展

其实, 这种消息订阅与发布的技术是可以扩展到全局的. 就算不是兄弟组件, 也是可以实现组件间通信的! 要是还可以传递函数, 就更加轻松了!
