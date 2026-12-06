## 什么是 Hooks

**Hook** 是 React 16.8.0 中新增加的特性. 可以帮助在函数式组件中使用不同的 React 功能.

## Hooks 使用规则

1. 只能在组件或者其他自定义 Hook 中调用
2. 只能在组件的顶层使用, 不能嵌套 if, for 或者其他函数中

## 基础 Hooks

> 一些比较常用的 Hooks, 基本上所有的业务开发都能用到

### useState

useState 其实就是一个函数, 用来给组件添加一个状态变量. 之前我们是直接使用的一个大 state, 这里我们就可以单独的创建一个变量, 脱离原本的 state 了.

该函数的返回值为一个数组, 第一个参数是状态变量, 第二个参数是 set 函数, 用来修改创建的状态变量. 其中, useState 的参数将会作为状态变量的初始值.

我们创建函数式的组件, 可以写出基本语法如下:

```jsx
// App.jsx ///

import {useState} from "react";

function App() {
    // 定义一个状态变量
    const [count, setCount] = useState(0);
    return (
        <>
            <h1>Counter is {count}</h1>
            <button onClick={() => setCount(count + 1)}>+1</button>
        </>
    );
}

export default App
```

这样就不需要写那么多的 setState 之类的东西了, 一下子简化了不少.

不过这里还是需要注意, 就算 count 是一个变量, 我们也不能直接 `count++` , 因为它毕竟还是一个状态, 不会引发更新.

简单说, 我们应当始终覆盖原来的值, 而不是尝试直接修改原来的值.

---

对于类来说, 其实差不多, 不过我们可以使用三点运算符来简化我们的操作:

```jsx
import {useState} from "react";

function App() {
    // 定义一个状态变量
    const [person, setPerson] = useState({
        name: "yyt",
        age: 18,
        counter: 0
    });

    const addOne = () => {
        setPerson({
            ...person,
            counter: person.counter + 1
        })
    }

    return (
        <>
            <h1>name: {person.name}</h1>
            <h2>age: {person.age}</h2>
            <h3>counter: {person.counter}</h3>
            <button onClick={addOne}>Counter + 1</button>
        </>
    );
}

export default App
```

![GIF 2025-5-13 18-44-16|155](../../../../_attachments/GIF%202025-5-13%2018-44-16-20250513184427-7ji6h1q.gif) ​

### useReducer

用来管理比 useState 更加复杂的状态的时候会更加方便, 可以通过一个函数来管理状态.

该钩子的返回值差不多, 返回一个状态以及一个 action 回调函数, 参考代码如下:

```jsx
import {useReducer} from "react";

function App() {
    // 首先需要准备一个回调函数 reducer
    const countReducer = (state, action) => {
        switch (action) {
            case 'increment':
                return state + 1;
            case 'decrement':
                return state - 1;
            default:
                return state;
        }
    }
    // 使用useReduce钩子
    const [count, countDispatch] = useReducer(countReducer, 0);
    return (
        <>
            <h1>Not the count is: {count}</h1>
            <button onClick={() => {
                countDispatch('increment')
            }}>Count + 1
            </button>
            <button onClick={() => {
                countDispatch("decrement")
            }}>Count - 1
            </button>
        </>
    );
}

export default App
```

这里的 dispatch 一旦调用, 就会自动调用 reducer 中的方法, 并且根据 action 有条件的初始化状态; reducer 中则需要返回新的状态, 而不是直接进行更改.

> [!note]
> 这里虽然报了参数不存在, 但是一定要写! 否则无效!

![|275](../../../../_attachments/GIF%202025-5-14%207-58-06-20260208235616-f7jkt60.gif)

### useEffect

这个钩子会在对应组件发生变化的时候自动调用传入的回调函数. 比如我希望网页的标题栏不断显示当前的 counter 是多少, 就可以使用这个副作用钩子.

这里传入两个参数即可, 第一个参数是回调函数, 也就是渲染后执行的代码; 第二个参数是监听的状态变量, 只要变了就会产生副作用.

```jsx
import {useEffect, useState} from "react";

function App() {
    const [counter, setCounter] = useState(0);

    // 添加副作用钩子
    useEffect(() => {
        document.title = `Counter: ${counter}`
    }, [counter]);

    // 添加副作用钩子
    return (
        <>
            <h1>Not the count is: {counter}</h1>
            <button onClick={() => {
                setCounter(counter - 1)
            }}>counter - 1
            </button>
            <button onClick={() => {
                setCounter(counter + 1)
            }}>counter + 1
            </button>
        </>
    );
}

export default App
```

这样标题栏就会跟随我们的点击而变化啦:

![|275](../../../../_attachments/GIF%202025-5-14%208-06-12-20260208235616-ev29end.gif)

### useRef

假如说, 我希望能够获取页面上一个输入框中的内容. 之前我们可以给一个标签添加 ref 属性, 但是在函数式组件中, 我们直接定义一个 ref 出来.

```jsx
function App() {
    // 定义ref容器
    const inputRef = useRef()

    // 定义展示内容的函数
    const showInfo = () => {
        console.log(inputRef);
        alert(inputRef.current.value);
    }

    return (
        <>
            <h1>Hello World</h1>
            <input ref={inputRef} placeholder={"输入一些内容"}/>
            <button onClick={showInfo}>Show Info</button>
        </>
    )
}
```

使用方法是一摸一样的, 直接进行绑定即可. 效果呈现也是正确的.

![|500](../../../../_attachments/Pasted%20image%2020250515203709-20260208235616-eaxvtyx.png)

### useMemo

如果我们有一个需求, 进入页面后, 根据数据渲染一个数组出来, 并且渲染到页面上. 如果这个数组一般是不会变化的, 但是数组很大, 那么之前的 useState 就会在每次加载都调用, 很不友好.

所以我们可以使用 `useMemo` 钩子函数, 仅仅在依赖更改的时候才会重新渲染. 例如下面是课表代码中, 用来获取开始时间列表的代码:

```tsx
const startCourseList = useMemo(() => {
  // 获取当前一天有多少节课
  let counter = 0;
  COURSE_CONFIG_LIST.forEach((item) => {
    counter += item.jieshu;
  });
  // 获取节数列表
  const lis: Record<string, string | number>[] = [];
  for (let i = 0; i < counter; i++) {
    lis.push({
      label: `第${i + 1}节`,
      value: i,
    });
  }
  return lis;
}, []);
```

可以看到, 每次更新都在进行 for 循环来更新数据, 如果使用 useState, 则会造成不必要的性能开销. 所以这里使用 useMemo, 直接固定其中的数据即可.

### useCallback

和 useMemo 齐名, useMemo 是用来储存数据的, useCallback 则是用来储存函数的, 当组件树变得复杂的时候, 需要将回调函数作为 props 传递给子组件的时候, 可以使用这个 Hooks.

它可以确保子组件不会因为父组件重新生成引用不同的函数而被重新渲染.

```tsx
import { useCallback } from "react";

const App = () => {
  // 缓存函数
  const myFunc = useCallback(() => {
    console.log("Hello World");
  }, []);

  return (
    <div>
      {/* 正常当做一个函数调用 */}
      <h1 onClick={myFunc}>Hello World</h1>
    </div>
  );
};

export default App;
```

## 进阶 Hooks

> 可能之前的 Hooks 不够用了, 或者我们想要实现一些更加高级的功能, 则可以试试下面的这些 Hooks.

### useContext

如果我们全局有一个配置, 现在需要获取; 或者是一个位于组件树底层的组件, 需要用到最顶层组件的某个状态, 使用 props 是不合理的, 这会难以维护.

可以通过 useContext 广播数据, 让所有子组件都可以使用.

要使用的话, 分为三个步骤:

1. 创建 Context: `createContext` 建立广播
2. 提供数据: `Provider` 顶层组件中进行广播
3. 消费数据: `useContext` 在需要数据的组件中读取

比如说, 顶层提供一个全局配置, 用来配置所有组件的主题. 这里先创建一个 `providers/ThemeProvider.tsx`, 模块化文件:

```tsx
import { createContext, useState, type FC, type ReactNode } from "react";

// 创建context
// eslint-disable-next-line react-refresh/only-export-components
export const ThemeContext = createContext<{
  theme: string;
  toggleTheme: () => void;
}>({
  theme: "light",
  toggleTheme: () => {},
});

const ThemeProvider: FC<{
  children: ReactNode;
}> = ({ children }) => {
  // 这里也需要储存配置信息
  const [theme, setTheme] = useState("light");

  // 切换主题方法
  const toggleTheme = () => {
    setTheme(theme === "light" ? "dark" : "light");
  };

  // 包裹子元素
  return (
    <ThemeContext.Provider value={{ theme, toggleTheme }}>
      {children}
    </ThemeContext.Provider>
  );
};

export default ThemeProvider;
```

然后在顶层使用这个 ThemeProvider:

```tsx
import { useContext } from "react";
import ThemeProvider, { ThemeContext } from "./provider/ThemeProvider";

// 假设这是子组件
const SubComponent = () => {
  // 子组件中, 通过hooks获取参数
  const { theme, toggleTheme } = useContext(ThemeContext);
  return (
    <div>
      <div>Theme is {theme}</div>
      <button onClick={toggleTheme}>Change</button>
    </div>
  );
};

const App = () => {
  return (
    <ThemeProvider>
      <div>Hello World</div>
      <SubComponent />
    </ThemeProvider>
  );
};

export default App;
```

这样就可以使用了:

![2602101620](../../../../_attachments/2602101620-20260227145948-np92wxc.gif)

### useImperativeHandle

有的时候, 我们希望父组件直接调用子组件的某些方法, 比如让输入框聚焦. 这个时候我们就需要使用这个 Hooks 了; 当然, 还需要搭配一个 forwardRef 进行使用.

---

默认来说, React 组件时隐藏内部实现细节的, 如果给一个自定义组件传递 ref, 它是拿不到内部 DOM 的.

forwardRef 的作用就是转发, 允许组件接收一个 ref, 并且进一步传递给内部的某个子元素.

我们会这么写:

```tsx
import { forwardRef, type Ref } from "react";

// 定义子组件
const MyInput = forwardRef((props, ref: Ref<HTMLInputElement>) => {
  return <input {...props} ref={ref} />;
});
```

随后, 我们可以使用 useImperativeHandler, 自定义暴露给父组件的实例值.

> [!info]
> 这里引入了 TS 的各种类型, 可以记忆一下, 用到的话会很方便

```tsx
import {
  forwardRef,
  useImperativeHandle,
  useRef,
  type InputHTMLAttributes,
} from "react";

// 定义要暴露的接口类型
export interface MyInputHandle {
  focusInput: () => void;
}

// 定义props的类型 有点复杂
interface MyInputProps extends InputHTMLAttributes<HTMLInputElement> {
  // 防止空interface报错, 不重要
  maybe?: boolean;
}

// 定义子组件
export const MyInput = forwardRef<MyInputHandle, MyInputProps>((props, ref) => {
  // 输入框的ref
  const inputRef = useRef<HTMLInputElement>(null);

  // 暴露一些方法
  useImperativeHandle(ref, () => ({
    // 提供一个对象, 方法可以写在里面
    focusInput: () => {
      // 比如 聚焦输入框
      inputRef.current?.focus();
    },
  }));
  return <input {...props} ref={inputRef} />;
});
```

然后父组件就可以使用了.

```tsx
import { useRef } from "react";

import { MyInput, type MyInputHandle } from "./components/MyInput";

const App = () => {
  // 记录ref
  const inputRef = useRef<MyInputHandle>(null);

  return (
    <div>
      <div>Hello World</div>
      <button
        onClick={() => {
          // 调用上面的方法
          inputRef.current?.focusInput();
        }}
      >
        Focus
      </button>
      <MyInput ref={inputRef} />
    </div>
  );
};

export default App;
```

这样就是一个完整的 TS 案例了!
