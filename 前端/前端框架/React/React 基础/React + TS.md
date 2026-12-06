## 项目创建

这里我们可以直接使用 `vite` 创建项目. 不过需要指定使用 ts 类型.

```bash
npx create-vite
```

![|375](../../../../_attachments/Pasted%20image%2020250517082610-20260208235616-kdktcto.png)

安装依赖后, 开启项目即可.

## React 引入

### 目录结构

观察一下, 这里的目录其实存在一些不一样. 多了一个 `tsconfig.json`​, 这个就是 TS 的配置文件; 随后还有 `tslint` 的代码检查文件, 后续可能修改一下, 以避免某些意外错误.

![|232](../../../../_attachments/Pasted%20image%2020250517083007-20260208235616-andcrf0.png)

### React 的引入

之前我们的写法是类似于这样的:

```jsx
import React from "react";
```

但是现在是 TS 了, 我们的写法变成了这样子:

```tsx
import * as React from "react";
```

## 组件创建

组件创建也是在 components 文件中的, 不过组件的文件名后缀为 `tsx`. 文件中, 如果需要使用 React 对象, 则需要修改引入方式, 同时类式组件中, render 前面是有一个 public 的:

```tsx
import * as React from "react";

export default class Hello extends React.Component {
    public render() {
        return (
            <div>
                Hello Component
            </div>
        );
    }
}
```

使用的时候和之前一样的, 没有区别:

```tsx
// 引入组件
import Hello from "./components/Hello.tsx";

function App() {
    return (
        <>
            <div>
                Hello react TS
            </div>
            <Hello/>
        </>
    )
}

export default App
```

## 数据传递 props

### 基础使用

假如我现在希望给 Hello 组件传递一个参数, 之前我们就是直接进行传递的, 现在需要进行类型声明. 在 Hello 组件, 我们需要声明一个接口, 接口开头必须是**大写字母 I**, 否则报错.

另外, 这里的 props 类型接口需要作为泛型传递给 Component, 这样才会检测到.

```tsx
import * as React from "react";

// 声明接口
interface IProps {
    title: string
}

export default class Hello extends React.Component<IProps> {
    public render() {
        return (
            <>
                <div>
                    Hello Component
                </div>
                <h5>Title is {this.props.title}</h5>
            </>
        );
    }
}
```

在 App 组件中, 参数正常传递即可, 和之前一样 (不过需要符合类型)

```tsx
<Hello title={"YYt and Lc"}/>
```

### 设置可选

刚才的 props 都是必要参数, 一定要传入否则报错, 我们可以在声明接口的时候加上一个 `?` 表示该参数为可选参数.

```tsx
import * as React from "react";

// 声明接口
interface IProps {
    title: string,
    age?: number
}

export default class Hello extends React.Component<IProps> {
    public render() {
        // 解构赋值
        const {title, age} = this.props;
        return (
            <>
                <div>
                    Hello Component
                </div>
                <h5>Title is {title}</h5>
                <h5>Age is {age === undefined ? "Not Set" : age}</h5>
            </>
        );
    }
}
```

现在传入了会正常显示, 不传入则不会.

![|177](../../../../_attachments/Pasted%20image%2020250517084544-20260208235616-ez1nt5v.png)

### 函数式组件

函数式组件有一些不一样, 可以参考如下代码:

```tsx
import * as React from "react";

interface IProps {
    name: string,
    age: number
}

const Hello: React.FC<IProps> = ({name, age}) => {
    return (
        <>
            <h1>Name is {name}</h1>
            <h2>Age is {age}</h2>
        </>
    )
}

export default Hello
```

## 状态管理 state

该有什么状态, 也是通过接口进行声明的. 声明后, 还是通过泛型传递给 Component 就可以使用了.

```tsx
// 声明状态接口
interface IState {
    count: number
}

// 使用接口
export default class Hello extends React.Component<IProps, IState> {...}
```

随后我们需要实现这个接口 (这里声明为只读, 防止随便进行修改):

```tsx
{
    // 实现state
    public state: Readonly<IState> = {
        count: 1
    }
}
```

使用还是和之前一样, 直接通过 state 进行使用即可.

```tsx
<h3>Count is {this.state.count}</h3>
```

如果需要修改, 由于设置了只读, 所以不能直接 `this.state.count = 999` 这种格式来修改值了 (本身也是不可以的). 直接使用 setState 就可以, 完整代码如下.

```tsx
import * as React from "react";

// 声明Props接口
interface IProps {
    title: string,
    age?: number
}

// 声明状态接口
interface IState {
    count: number
}

export default class Hello extends React.Component<IProps, IState> {
    // 实现state
    public state: Readonly<IState> = {
        count: 1
    }

    // 设置一个更新的回调函数
    clickHandler = () => {
        console.log(this)
        const {count} = this.state;
        this.setState({
            count: count + 1
        })
    }

    public render() {
        // 解构赋值
        const {title, age} = this.props;
        return (
            <>
                <div>
                    Hello Component
                </div>
                <h5>Title is {title}</h5>
                <h5>Age is {age === undefined ? "Not Set" : age}</h5>
                <h3>Count is {this.state.count}</h3>
                <button onClick={this.clickHandler}>Change</button>
            </>
        );
    }
}
```

## 事件处理

我希望能够实现一个点击子组件, 给父组件调用事件传递数据的情况. 还是一样, 通过 props 进行传递, 不过这里还是一样, 需要声明传递的类型. 使用方法如下, 下面是完整代码:

```tsx
// App
// 引入组件
import Hello from "./components/Hello.tsx";

function App() {
    // 实现一下事件
    const myClickHandler = (data: number) => {
        console.log("Clicked!")
        console.log(`The Number is ${data}`)
    }
    return (
        <>
            <div>
                Hello react TS
            </div>
            <Hello title={"Lc Yyt"} age={19} onMyClick={myClickHandler}/>
        </>
    )
}

export default App
```

```tsx
import * as React from "react";

// 声明Props接口
interface IProps {
    title: string,
    age?: number,
    onMyClick: (data: number) => void
}

// 声明状态接口
interface IState {
    count: number
}

export default class Hello extends React.Component<IProps, IState> {
    // 实现state
    public state: Readonly<IState> = {
        count: 1
    }

    // 设置一个更新的回调函数
    clickHandler = () => {
        const {count} = this.state;
        this.setState({
            count: count + 1
        })
        this.props.onMyClick(count);
    }

    public render() {
        // 解构赋值
        const {title, age} = this.props;
        return (
            <>
                <div>
                    Hello Component
                </div>
                <h5>Title is {title}</h5>
                <h5>Age is {age === undefined ? "Not Set" : age}</h5>
                <h3>Count is {this.state.count}</h3>
                <button onClick={this.clickHandler}>Change</button>
            </>
        );
    }
}
```

其实最重要的就是多了点类型配置.

## 条件与列表

例如我需要遍历一个传入的数据列表.

```tsx
// 引入组件
import Hello from "./components/Hello.tsx";

// 定义一个数据列表
const data = [
    {name: "yyt", age: 18},
    {name: 'lc', age: 19}
];

function App() {
    return (
        <>
            <Hello data={data}/>
        </>
    )
}

export default App
```

那么接收的 Hello 组件中, 也应当有对应类型的限制, 否则直接报错

```tsx
import {Component} from "react";

// 定义传入的data类型为一个数组
interface IProps {
    data: {
        name: string,
        age: number
    }[]
}

class Hello extends Component<IProps> {
    public render() {
        return (
            <>
                <h1>Hello World</h1>
                {
                    this.props.data.map((item) => {
                        ...
                    })
                }
            </>
        )
    }
}

export default Hello
```

![|334](../../../../_attachments/Pasted%20image%2020250517101330-20260208235616-oif0dew.png)
