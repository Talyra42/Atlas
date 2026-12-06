## redux 理解

### redux 是什么

redux 是一个专门用来做状态管理的 JS 库, 并不是 react 的一个插件库, 而是所有 JS 通用的一个库. 它可以用在 react, angular, vue 之类的项目当中, 不过一般和 react 配合使用.

简单说, 它的作用就是 **集中式的管理 react 中的多个组件共享的状态** .

> 假设有这样一个嵌套组件: A->B->C->D, E, F->G
>
> 如果我们希望能够让 D 组件中的信息, 其他的所有组件都可以进行访问, 之前的回调函数就太过于麻烦了.

### 什么情况下使用 redux

我们会在如下情况中使用 redux

1. 某个组件的状态, 需要让其他的组件都可以随时拿到
2. 一个组件需要改变另外一个组件的状态
3. 总体原则: 能不用就不用, 如果不用比较吃力, 再用

### redux 工作流程

大体可以参考如下原理图.

![](../../../../_attachments/Pasted%20image%2020250515232636-20260208235616-0974560.png)

我们可以假设, 现在有一个 Count 组件, 也就是下面的蓝色的组件. 为了告诉 redux 我们需要让数据变动, 走的就是左边的这条线了, 出现了一个 action creators. 其实就是一个创建 action 的东西. (这个 action 就是**动作对象**, 包含了动作的类型以及动作的数据.)

随后, 调用了一个 dispatch 的函数, 传入了 action. 这里的 dispatch 就是一个分发用的函数, 将动作对象进一步进行传递, 进而修改.

store, 其实就是一个商店, 或者说叫做调度者, 用来掌控全局的状态. 通过 dispatch 将 action 给了 store, store 会将动作交给正确的人来做事情, 在这里的人就是后面的 reducers.

reducers 会通过 action 和之前的初始状态, previousState 来返回新的状态, 随后返回修改好的新状态返还给 state, 随后通过新的方法 getState 就可以获取到更新后的状态了.

## 求和案例

### 纯 react 版

这里直接先写好 Count 组件:

```jsx
import React, {useRef, useState} from 'react';

function Count() {
    const selectRef = useRef();
    const [counter, setCounter] = useState(0);

    const increment = () => {
        // 先获取用户输入
        // 这里需要*1, 因为默认是字符串, 只能强制类型转换了
        setCounter(counter + 1 * selectRef.current.value);
    }

    const decrement = () => {
        setCounter(counter - 1 * selectRef.current.value)
    }

    const incrementIfOdd = () => {
        if (counter % 2 !== 0) {
            setCounter(counter + 1 * selectRef.current.value)
        }
    }

    const incrementAsync = () => {
        // 等待几秒后加法
        setTimeout(() => {
            setCounter(counter + 1 * selectRef.current.value)
        }, 1000)
    }

    return (
        <div>
            <h2>当前求和为: {counter}</h2>&nbsp;
            <select ref={selectRef}>
                <option value={1}>1</option>
                <option value={2}>2</option>
                <option value={3}>3</option>
            </select>&nbsp;
            <button onClick={increment}>+</button>
            &nbsp;
            <button onClick={decrement}>-</button>
            &nbsp;
            <button onClick={incrementIfOdd}>当前求和为奇数再加</button>
            &nbsp;
            <button onClick={incrementAsync}>异步加</button>
        </div>
    );
}

export default Count;
```

目标效果如下:

![|325](../../../../_attachments/GIF%202025-5-15%2023-56-20-20260208235616-wivj97e.gif)

### redux mini 版

其实我们用不到所有的 API, 这里只需要使用到两个 API, 就可以让 redux 开始工作. 上图中的 action creator 可以不用的, 自己写一个对象也可以; 但是 store 是最关键的, 必须得有; reducers 的话, 也得有.

我们首先安装 redux: `npm i redux`​, 然后创建 `redux` 目录以及其中的文件:

![|177](../../../../_attachments/Pasted%20image%2020250516080402-20260208235616-47a8dvx.png)

我们先实现最核心的内容, 也就是 store. 来到 `store.js` 文件, 可以写出如下代码.

```jsx
/*
该文件专门用来暴露一个store对象
整个应用只有一个store对象
 */

// 引入createStore 专门用来创建store对象
import {createStore} from 'redux'

// 引入为count服务的reducer
import countReducer from './count_reducer.js';

// reducer为store服务, 所以需要传入的就是reducers了
const store = createStore(countReducer)

// 暴露出来
export default store
```

上面代码中的 reducer 还没有写, 但是可以写一个默认暴露, 因为一个 reducer 就是一个 reducer, 不会有其他的过多作用. 来到 reducer 文件, 可以编写如下代码:

```jsx
/*
reducer可以接收到东西, 然后根据之前的状态, 处理状态并且返回新的状态
既然如此, reducer肯定是一个函数了

该文件是为了 创建一个为Count服务的reducer
 */

// reducer函数会收到两个参数 分别为之前的状态和动作对象
function countReducer(pre, action) {
    // 初始化的时候, 程序会出现这样的情况
    // store传入了一个空的action
    // 所以我们可以做一层判断来解决问题
    if (pre === undefined) {
        pre = 0;
    }

    // 这里的action是一个对象, 包含了type和data数据
    // type就是要干什么, 字符串; data就是传入的数据
    // 所以, 从action对象获取type和data
    const {type, data} = action;

    // 对于count组件, 我们有需要加法的运算, 所以判断是否为加, 也就是increment
    // 根据type 决定如何加工数据
    switch (type) {
        case 'increment':
            // 加法 就是之前的数据加上data
            return pre + data;
        case 'decrement':
            return pre - data;
        default:
            // 默认返回pre即可, 即解决了初始化, 又解决了意外输入
            return pre;
    }
}

// 最后导出 进而使用
export default countReducer
```

> reducer 不管太多的东西, 奇数偶数什么的不在这里进行判断!
>
> reducer 是一个**纯函数**

---

至此, 两个核心文件已经准备完毕, 回到 Count 组件中, 修改一下代码. 这里我们可以用到一个新的 API: `store.getState()` 获取状态变量!

```jsx
// 引入store 用于获取redux中保存的状态
import store from "../../redux/store.js";

// 使用API 获取存储的值
<h2>当前求和为: {store.getState()}</h2>&nbsp;
```

![|375](../../../../_attachments/Pasted%20image%2020250516082916-20260208235616-xd4k3kv.png)

页面已成功渲染! 那么我现在要修改加法, 其实就是通知 redux 加 value. 这里需要用到第二个 API 了: `store.dispatch()`, 传入 action 即可.

这里的 action 是一个对象, 需要 type 和 data 的数据, 传入即可:

```jsx
const increment = () => {
    store.dispatch({type: "increment", data: selectRef.current.value})
}
```

然而来到页面上, 并没有效果. 这是因为 redux 仅仅是维护了状态, 并没有调用 render. 这里需要某个办法, 检测到变化后, 调用 render.

我们需要在组件挂载的时候, 调用 `store.subscribe`​ 进行订阅, 只要 redux 中的值发生变化就会调用传入的回调函数. 这里调用 `this.setState({})` 就会直接触发 render 的触发.

> 这里修改为了类式组件, 方便调用对应的生命周期函数

```jsx
// 引入store 用于获取redux中保存的状态
import store from "../../redux/store.js";
import React, {Component, createRef} from "react";

class Count extends Component {
    selectRef = createRef()

    componentDidMount() {
        store.subscribe(() => {
            this.setState({})
        })
    }

    increment = () => {
        store.dispatch({
            type: "increment",
            data: this.selectRef.current.value * 1,
        })
    }

    decrement = () => {
        store.dispatch({
            type: "decrement",
            data: this.selectRef.current.value * 1,
        })
    }

    incrementIfOdd = () => {
        if (store.getState() % 2 !== 0) {
            this.increment();
        }
    }

    incrementAsync = () => {
        setTimeout(() => {
            this.increment();
        }, 1000)
    }

    render() {
        return (
            <div>
                <h2>当前求和为: {store.getState()}</h2>&nbsp;
                <select ref={this.selectRef}>
                    <option value={1}>1</option>
                    <option value={2}>2</option>
                    <option value={3}>3</option>
                </select>&nbsp;
                <button onClick={this.increment}>+</button>
                &nbsp;
                <button onClick={this.decrement}>-</button>
                &nbsp;
                <button onClick={this.incrementIfOdd}>当前求和为奇数再加</button>
                &nbsp;
                <button onClick={this.incrementAsync}>异步加</button>
            </div>
        );
    }
}

export default Count;
```

这样就使用 store 实现了一个 Counter:

![|350](../../../../_attachments/GIF%202025-5-16%2010-42-33-20260208235616-ogf1966.gif)

### redux 完整版

#### 添加 action creators

其实就是多了两个文件而已. 刚才我们省略了 actionCreator, 这里我们借助他们已经创建好的 action creator 试试. 在 `redux`​ 目录下, 创建一个新的文件: `count_action.js`.

![|156](../../../../_attachments/Pasted%20image%2020250516105102-20260208235616-gb1celn.png)

```js
/*
该文件专门为Count组件生成action对象
 */

// function createIncrementAction(data) {
//     return {
//         type: 'increment',
//         data: data
//     }
// }

/*
考虑到直接就是一个返回对象, 可以直接使用箭头函数
这里需要返回的式一个对象, 使用括号进行包裹, 否则代表的是函数体.
另外, 同名的属性可以简写, 直接写一个data即可

最后, 直接暴露方便使用即可
 */
export const createIncrementAction = data => ({type: 'increment', data: data})
export const createDecrementAction = data => ({type: 'decrement', data})
```

随后, 我们回到 Count 组件中, 改一下代码. 不要使用我们手写的 action 了

```jsx
// 引入store 用于获取redux中保存的状态
import store from "../../redux/store.js";
// 引入actionCreator 专门用于创建action对象
import {createIncrementAction, createDecrementAction} from '../../redux/count_action.js'
import React, {Component, createRef} from "react";

class Count extends Component {
    selectRef = createRef()

    componentDidMount() {
        store.subscribe(() => {
            this.setState({})
        })
    }

    increment = () => {
        const {value} = this.selectRef.current;
        store.dispatch(createIncrementAction(value * 1))
    }

    decrement = () => {
        const {value} = this.selectRef.current;
        store.dispatch(createDecrementAction(value * 1))
    }

    incrementIfOdd = () => {
        if (store.getState() % 2 !== 0) {
            const {value} = this.selectRef.current;
            store.dispatch(createIncrementAction(value * 1))
        }
    }

    incrementAsync = () => {
        setTimeout(() => {
            const {value} = this.selectRef.current;
            store.dispatch(createIncrementAction(value * 1))
        }, 1000)
    }

    render() {
        return (
            <div>
                <h2>当前求和为: {store.getState()}</h2>&nbsp;
                <select ref={this.selectRef}>
                    <option value={1}>1</option>
                    <option value={2}>2</option>
                    <option value={3}>3</option>
                </select>&nbsp;
                <button onClick={this.increment}>+</button>
                &nbsp;
                <button onClick={this.decrement}>-</button>
                &nbsp;
                <button onClick={this.incrementIfOdd}>当前求和为奇数再加</button>
                &nbsp;
                <button onClick={this.incrementAsync}>异步加</button>
            </div>
        );
    }
}

export default Count;
```

#### 添加常量模块

因为我们如果直接写单词的话, 容易拼写错误, 所以我们一般还会定义常量模块. 我们直接创建另外一个文件: `constant.js`, 内容注释如下:

```js
/*
该文件用来定义action中type类型的常量值
 */

export const INCREMENT = 'increment'
export const DECREMENT = 'decrement'
```

随后, 我们就可以修改刚才写的所有文件了, 比如在 reducer 文件中:

```js
// 引入常量
import {INCREMENT, DECREMENT} from "./constant.js";

function countReducer(pre, action) {
    if (pre === undefined) {
        pre = 0;
    }

    const {type, data} = action;
    switch (type) {
        case INCREMENT:
            // 加法 就是之前的数据加上data
            return pre + data;
        case DECREMENT:
            return pre - data;
        default:
            return pre;
    }
}

export default countReducer
```

在 action 中, 可以这样写:

```js
// 引入常量模块
import {INCREMENT, DECREMENT} from './constant.js'

export const createIncrementAction = data => ({type: INCREMENT, data: data})
export const createDecrementAction = data => ({type: DECREMENT, data})
```

至此, 我们就不怕单词写错了!

### 异步 action

简单说, 如果 action 的值是一个对象, 那么就是同步的 action; 否则如果 action 是一个函数, 则为一个异步的 action. 其实就是一个概念上的东西.

我有一个需求, 刚才存在一个异步加法, 点击后就会等待几秒后再更新. 我现在不想在组件中调用这个定时器了, 应该怎么做呢? 或者说, 我希望服务员能够几分钟后上菜, 这个等待几分钟不是我们客人做的事情, 而是服务员做的事. 这里就需要用到异步 action 了.

这里先改写一下代码, 引入, 然后再去实现这个异步 action.

```js
// 引入
import {
    createIncrementAction,
    createDecrementAction,
    createIncrementAsyncAction
} from '../../redux/count_action.js'

...

// 调用异步action
incrementAsync = () => {
    const {value} = this.selectRef.current;
    store.dispatch(createIncrementAsyncAction(value * 1, 500))
}
```

来到 action 文件, 可以写出来这样的异步 action 代码:

> 所谓的异步 action 就是说 action 的值是一个函数

```jsx
// 引入常量模块
import {INCREMENT, DECREMENT} from './constant.js'
import store from "./store.js";

export const createIncrementAction = data => ({type: INCREMENT, data: data})
export const createDecrementAction = data => ({type: DECREMENT, data})

// 异步action
/*
所谓的异步action 就是说action的值是一个回调函数
 */
export const createIncrementAsyncAction = (data, time) => {
    return () => {
        setTimeout(() => {
            // 接下来 通知redux加上data即可
            // store.dispatch({type: INCREMENT, data})
            store.dispatch(createIncrementAction(data))
        }, time)
    }
}
```

这样就可以了吗? 运行看看:

![](../../../../_attachments/Pasted%20image%2020250516120650-20260208235616-fctzcyl.png)

看来还需要一个中间件, 否则 redux 不认, 那么就按照他说的, 直接安装一下:

```bash
npm i redux-thunk
```

随后, 我们在 store 中进行引入.

```jsx
// 额外引入一个中间件调用的函数, 用来引入中间件.
import {createStore, applyMiddleware} from 'redux'
import countReducer from './count_reducer.js';

// 引入中间件
import {thunk} from 'redux-thunk'

// 这里需要传入中间件
const store = createStore(countReducer, applyMiddleware(thunk))

// 暴露出来
export default store
```

#### 扩展

刚才的 action 文件中, 其实这个异步方法在调用的时候会自动传入一个 dispatch, 所以不需要引入 store 再调用, 直接通过传入的方法即可:

```js
import {INCREMENT, DECREMENT} from './constant.js'

export const createIncrementAction = data => ({type: INCREMENT, data: data})
export const createDecrementAction = data => ({type: DECREMENT, data})

export const createIncrementAsyncAction = (data, time) => {
    // 默认会传入这样的一个东西
    return (dispatch) => {
        setTimeout(() => {
            dispatch(createIncrementAction(data))
        }, time)
    }
}
```

> [!warning] 备注
> ‍
>
> 异步 action 不是必须要用的, 实现的方法其实完全可以在组件中实现.

## Redux Toolkit

### 介绍

毕竟现在的 React, 大部分使用的都是 Hooks 的语法. 所以 Redux 也有对应的 Hooks 语法. 同时为了提升开发效率, 我们一般不会使用普通的 redux, 而是结合 redux-toolkit 进行开发.

直接进行安装即可 (需要安装 react-redux)

```bash
npm i react-redux @reduxjs/toolkit
```

下面标题的顺序就是基本的使用流程了.

### 创建 slice

一个状态, 比如一个计数器, 或者学生列表, 其实都是一个一个的切片. 我们只需要创建切片, 最后将切片进行引入, 就可以快速的实现全局状态的获取, 修改了.

例如下面的代码:

```tsx
import { createSlice } from "@reduxjs/toolkit";

const counterSlice = createSlice({
  // 切片名称
  name: "counter-slice",
  // 初始值
  initialState: {
    counter: 0,
  },
  // 操作数据的方法
  reducers: {
    increment(state) {
      state.counter += 1;
    },
    decrement(state) {
      state.counter -= 1;
    },
    setCounter(state, action) {
      state.counter = action.payload;
    },
  },
});

export const { increment, decrement, setCounter } = counterSlice.actions;

export default counterSlice;
```

这里除了暴露基本的切片, 也暴露了一些 actions. 这是因为如果我们要手写 dispatch 的 action, 则需要用到切片的名称. 但是这个名称可能后期会变, 如果我们直接写死, 很容易造成难以维护的问题.

所以, 干脆直接导出 actions, 使用的时候使用即可.

### 创建 store

有了切片还不够, 我们还需要将需要的东西进行聚合. 所以我们创建 `index.js`, 作为 store. 里面可以写出如下代码:

```tsx
import { configureStore } from "@reduxjs/toolkit";
import counterSlice from "./counter";

// 合并两个切片
const store = configureStore({
  // 只需要写一个reducer 没有s
  reducer: {
    // 还是需要加以区分的 按照对象的形式来写就行
    counter: counterSlice.reducer,
  },
});

// 导出
export default store;
```

### 导入 store

定义好了, 还需要在全局进行导入使用. 在 `main.js`​, 或者其他入口文件中, 使用 `Provider` 导入 store 即可.

```jsx
import { createRoot } from 'react-dom/client'
import App from './App.jsx'
import { Provider } from 'react-redux'
import store from './store/index.js'

createRoot(document.getElementById('root')).render(
  <Provider store={store}>
    <App />
  </Provider>
)
```

### 使用 store

我们使用钩子语法. 在需要的组件中, 使用 `useSelector`​ 来使用某个切片, 并且使用 `useDispatch` 来调用切片中的 action.

```jsx
import { useDispatch, useSelector } from "react-redux"
import { setCounter } from "./store/counter"

function App() {
  // 引入切片
  const counter = useSelector(state => state.counter)
  // 引入dispatch
  const dispatch = useDispatch()
  return (
    <>
      <h1>
        {/* 直接使用某个内容 */}
        根组件 {counter.counter}
      </h1>
      <button onClick={() => {
        // 通过dispatch + action来修改全局状态
        dispatch(setCounter(counter.counter + 1))
      }}> +1 </button >
    </>
  )
}

export default App
```

---

这么一看, redux 的使用就变得简单很多了.

![|143](../../../../_attachments/GIF%202025-6-20%2012-44-59-20260208235616-s8s8fuy.gif)
