## 引入

### React 是什么

根据官网: 这是一个用于构建用户界面的 JS 库.

![](../../../../_attachments/Pasted%20image%2020250704102912-20260208235616-k989htr.png)

比如, 我希望在页面上展示学生的信息, 那么使用 JS, 就是操作各种 DOM, react 就是帮助我们操作 DOM 的一个框架. 另外, React 也有一些处理数据的作用, 可以将传入的数据进行处理后, 再进行渲染.

总结来说, React 就是一个将数据渲染为 HTML 视图的开源 JavaScript 库.

### 谁开发的

当然是知名的 Facebook 开发的! 不过一开始, 其实是 Facebook 的一个工程师实现的, 随后 Facebook 进行了升级部署, 最后宣布开源.

### 为什么要学习

因为原生的 JS 效率太低了, 并且太过于繁琐. 比如我要获取某个元素, 代码量会很大, 因为我们是根据 DOM 来操作 UI 的.

JS 会造成浏览器的大量重绘重排, 数据量大了会非常的可怕.

另外, JS 是没有组件化的编码方案的, 代码的复用率较低.

### React 的特点

React 有组件化的模式, 以及**声明式的编码**, 提高了开发效率以及组件的复用率.

> 声明式, 就是自动识别的一种方法, 不需要我们一步步教编译器怎么做.

另外, React Native 也可以进行移动端的开发, 最重要的, React 存在虚拟 DOM 的概念, 不需要我们操作真实 DOM 了. 例如, 我原来页面上显示了两个人的列表, 现在我请求了另外的人, 如果使用最简单的 JS, 则原来的 DOM 直接被替换掉了, 这不是我们所希望的. 如果使用 React, 则不会替换掉原来的 DOM, 大大提升了运行效率.

> 原理就是先存在虚拟 DOM 中, 新的数据来了以后, 生成新的虚拟 DOM, 进行比较, 原来的一样的虚拟 DOM 对应的真实 DOM 是不会进行修改的, 但是新的 DOM 则会进行新的渲染.

### JS 基础知识

至少需要具备如下基础知识:

1. this 的指向的判断
2. class 类的概念
3. ES6 语法规范
4. npm 包管理器
5. 原型, 原型链
6. 数组的常用方法
7. 模块化

## React 的基本使用

### Hello React

为了方便引入, 我们可以先使用引入 js 的方式来学习 react. 直接引入需要的 js 文件即可:

> 注意, 这里的引入顺序不能变, 否则会报错的! 因为先有核心库, 才有后来的扩展库.

```html
<script src="https://lf26-cdn-tos.bytecdntp.com/cdn/expire-1-M/react/18.2.0/umd/react.production.min.js" ></script>
<script src="https://lf3-cdn-tos.bytecdntp.com/cdn/expire-1-M/react-dom/18.2.0/umd/react-dom.production.min.js"></script>
<script src="https://lf9-cdn-tos.bytecdntp.com/cdn/expire-1-M/babel-standalone/6.26.0/babel.min.js" ></script>
```

我们直接创建一个 `html` 文档, 即可开始学习之旅.

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Hello React</title>
</head>
<body>
<!-- 首先 需要准备好一个容器 -->
<div id="test"></div>
<!--引入React的核心库-->
<script src="https://lf26-cdn-tos.bytecdntp.com/cdn/expire-1-M/react/18.2.0/umd/react.production.min.js"></script>
<!--引入React的DOM操作库-->
<script src="https://lf3-cdn-tos.bytecdntp.com/cdn/expire-1-M/react-dom/18.2.0/umd/react-dom.production.min.js"></script>
<!--引入babel 将jsx转换为js-->
<script src="https://lf9-cdn-tos.bytecdntp.com/cdn/expire-1-M/babel-standalone/6.26.0/babel.min.js"></script>

<!--写脚本-->
<!--这里需要注意 写的不是jsx 而是babel, 表示需要它进行帮忙翻译-->
<script type="text/babel">
    // 首先, 我们需要先有数据
    // 1. 创建虚拟DOM
    const V_DOM = <h1>Hello, React</h1>; // 注意, 这里不需要写引号, 因为不是字符串
    // 2. 渲染虚拟DOM到页面
    ReactDOM.render(V_DOM, document.getElementById("test"))
</script>
</body>
</html>
```

![image](../../../../_attachments/image-20250511200146-x3wh9mm.png)

打开浏览器, 成功渲染出来了 Hello React!

这里有如下点需要注意:

1. 引入库是有顺序要求的
2. script 的 type 是 babel, 否则直接报错
3. React 中, JS 可以和 HTML 混写, 千万不要写双引号, 否则就是一个普通的字符串了.

这里需要注意: `ReactDOM.render(V_DOM, document.getElementById("test"))` 是一个覆盖的动作, 并不是追加, 所以如果写很多个, 则以最后一个为准. 那么怎么添加呢? 后面学到组件就知道了 √

### 创建虚拟 DOM 的两种方式

刚才写的, 其实就是通过 JSX 来创建虚拟 DOM 了, 写起来比较简单; 不过, 也可以使用最简单的 JS 来创建虚拟 DOM.

```html
<script type="text/javascript">
    // 创建虚拟DOM
	// 传入的东西是: 标签名, 标签属性, 标签内容
    const V_DOM = React.createElement('h1', {id: 'title'}, 'Hello React - 2')
    // 渲染
    ReactDOM.render(V_DOM, document.getElementById('test'))
</script>
```

![image](../../../../_attachments/image-20250511201344-buk5hbd.png)

所以, 不用 JSX 也是可以实现的; 但是呢, 我希望 `<h1>`​ 里面还有一个 `span` 标签, 那么这种纯 JS 的写法就麻烦了.

下面的这种 JSX 会更为简单:

```html
<script type="text/babel">
    // 创建虚拟DOM
    const V_DOM = <ul>
        <li>Hello</li>
        <li>World</li>
    </ul>;
    // 渲染
    ReactDOM.render(V_DOM, document.getElementById('test'));
</script>
```

![|220](../../../../_attachments/image-20250511201908-b6e5w5c.png)

总结来说, JSX 就是为了更加简单的创建虚拟 DOM, 并且支持多级结构! 不过呢, 其实 JSX 就是 JS 写法的一种语法糖, 让写代码更加简单, 优雅.

### 虚拟 DOM 与真实 DOM

我们可以在控制台中输出看看, 这个虚拟 DOM 到底是个什么:

```html
<script type="text/babel">
    // 创建虚拟DOM
    const V_DOM = <ul>
        <li>Hello</li>
        <li>World</li>
    </ul>;
    // 渲染
    ReactDOM.render(V_DOM, document.getElementById('test'));
    // 输出查看
    console.log(V_DOM)
</script>
```

![|250](../../../../_attachments/image-20250511202217-kuwnzhf.png)

由此, 虚拟 DOM 其实就是一个对象, 和真实 DOM 的区别是什么呢? 真实 DOM 其实在控制台中, 就是标签.

虚拟 DOM 比较的轻, 但是真实 DOM 的属性则多得多了. 不过呢, 虚拟 DOM 最终会被转换为真实 DOM, 呈现在页面中.

## JSX

### 什么是 JSX

其实就是 JavaScript XML, 一种类似于 XML 的 JS 扩展语法.

本质是 `React.createElement()`  的语法糖, 可以用来简化创建虚拟 DOM.

### JSX 语法规则

1. 定义虚拟 DOM 的时候, 不要写引号!
2. 如果需要读取变量, 或者混入 JS 代码的时候, 需要使用花括号 `{}` 包裹起来.
3. 如果想要使用某个样式, 不允许写 `class=xxx`​, 而是需要使用 `className=xxx` ​这种.
4. 如果想要写行内的 style, 不能直接 `color: white`​ 这种. 只能通过 key-value 的形式来写, 应该使用 `{{}}` 来写需要的行内样式.
5. JSX 要求, 只能有一个根标签. 只要两个根标签, 直接报错!
6. 对于 input 标签, 一定需要闭合! 要么自结束, 要么写前后两个标签.
7. 虽然可以写自定义标签, 不过不能乱写, 如果是组件, 则首字母大写, 否则不要乱写. 因为如果是小写字母开头, 则自动转换为一个 html 标签, 如果 html 中没有该标签对应的同名元素, 则报错. 另外, 如果改为大写, 有组件才不会报错, 否则直接报错: **组件未定义.**

包含所有注意点的代码如下:

```html
<script type="text/babel">
    // 定义变量
    const myID = "Kaede";
    const myData = "Hello React";
    // 创建虚拟DOM
    const V_DOM = <div>
        <ul>
            <li className="normal-background">{myID}</li>
            <li style={{color: "red", fontSize: "30px"}}>{myData.toLowerCase()}</li>
        </ul>
        <input type="text" />
        <good>自定义标签</good>
    </div>;
    // 渲染
    ReactDOM.render(V_DOM, document.getElementById('test'));
</script>
```

![image](../../../../_attachments/image-20250511204324-2xlf5o2.png)

### JSX 小练习

综合上面学习的内容, 我们可以写一个简单的小练习: 渲染一个列表出来. 如果我们写死, 可以这么写:

```html
<script type="text/babel">
    // 创建虚拟DOM
    const V_DOM = <div>
        <h1>前端js框架列表</h1>
        <ul>
            <li>React</li>
            <li>Vue</li>
            <li>Angular</li>
        </ul>
    </div>;
    // 渲染
    ReactDOM.render(V_DOM, document.getElementById('test'));
</script>
```

可是显然, 我们不希望这样子, 我们希望它根据一个数组来动态的进行渲染:

```html
<script type="text/babel">
    // 定义数据
    const data = ["Angular", "react", "vue"];
    // 创建虚拟DOM
    const V_DOM = <div>
        <h1>前端js框架列表</h1>
        <ul>
            {data}
        </ul>
    </div>;
    // 渲染
    ReactDOM.render(V_DOM, document.getElementById('test'));
</script>
```

![|330](../../../../_attachments/image-20250511222654-fow5kri.png)

这并不是我们期待的效果, 但是 React 确实自动进行遍历了! 这说明, **React 会自动对数组进行遍历**.

> 不过, 对象是不能自动遍历的, 会提示你使用数组来进行遍历

我现在希望, 这个数据编程有加工后的数据, 想要循环是不可以的! 因为: <span data-type="text" style="background-color: var(--b3-card-info-background); color: var(--b3-card-info-color);">标签中只能放入 JS 表达式</span>. JS 表达式并不是 JS 代码, 表达式是有一个值的, 可以放在任何一个需要值的地方, 比如这些:

- `a` 自动找到这个变量并且返回对应的值
- `a + b` 计算后的值进行返回
- `demo(1)` 函数调用的返回值
- `arr.map()` 返回加工后的数组
- `function test () {}` 定义一个函数也是有返回值的, 就是这个函数本身.

语句, 或者代码, 则是下面这些:

- `if () {}`
- `for () {}`
- `switch () {}`

---

所以, 这里我需要将字符串加工成一个东西, 就可以使用 map 函数了. 进行加工, 可以得到如下代码:

```html
<script type="text/babel">
    // 定义数据
    const data = ["Angular", "react", "vue"];
    // 创建虚拟DOM
    const V_DOM = <div>
        <h1>前端js框架列表</h1>
        <ul>
            {
                data.map((item) => {
                    return <li>{item}</li>;
                })
            }
        </ul>
    </div>;
    // 渲染
    ReactDOM.render(V_DOM, document.getElementById('test'));
</script>
```

![|330](../../../../_attachments/image-20250511223722-bx2e7b2.png)

不过, 可能出现报错, 说明每个子元素都应该有一个唯一值 Key, 只要唯一就行.

### 模块(化)与组件(化)

模块, 就是向外提供特定功能的 JS 代码, 简单说就是一个单独的 JS 代码文件. 只要拆开, 就可以多次复用不同的 JS 代码, 进而提高开发的效率, 以及运行的效率.

比模块高一个等级, 就是组件. 组件, 就是用来实现局部功能的代码和资源的整合. 比如, 我把头部 Header, 拆分出来, 作为一个单独的组件, 方便进行直接的使用. 这样, 组件就可以直接进行复用了!

模块化, 自然就是模块的动词, 意思就是: 应用的 js 都以模块来进行编写, 这个引用就是一个模块化的应用.

组件化, 顾名思义, 就是这个引用是以多组件的形式来实现的, 那么这个应用就是一个组件化的应用.
