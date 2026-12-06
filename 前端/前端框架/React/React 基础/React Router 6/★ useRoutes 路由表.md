## 基本使用

下面的那么多路由, 其实不一样的就是目标 url 以及一个 element. 既然如此, 可以进行一定的精简.

```jsx
// 定义路由表
// 路由表, 储存的是一个数组, 每个元素都是一个对象
const element = useRoutes([
    {
        path: '/home',
        element: <Home/>
    },
    {
        path: '/about',
        element: <About/>
    },
    // 重定向部分
    {
        path: '/',
        element: <Navigate to={'/home'}/>
    }
])
```

随后, 下面的 `Routes` 组件可以直接删掉了, 使用这个路由表即可.

```jsx
{/*注意 这里原本的Routes直接没了, 替换为了下面的花括号的内容!*/}
<div className="panel-body">
    {element}
</div>
```

这就比 React Router 5 的简单多了!

## 路由表

这样并不是最优的, 因为我们写在了一个组件里面. 我们一般会定义一个新的文件夹: `routes`, 里面定义这些路由规则进行使用.

我们拿走的只是规则, 也就是里面的数组, 别的不需要拿走.

```js
// routes/index.jsx
import Home from "../pages/Home.jsx";
import About from "../pages/About.jsx";
import {Navigate} from "react-router-dom";

export default [
    {
        path: '/home',
        element: <Home/>
    },
    {
        path: '/about',
        element: <About/>
    },
    // 重定向部分
    {
        path: '/',
        element: <Navigate to={'/home'}/>
    }
]
```

随后回来引入并且使用即可:

```jsx
// 引入路由表
import routes from "./routes/index.js";

...

// 获取内容
const element = useRoutes(routes)
```
