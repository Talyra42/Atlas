## Vue 是什么

Vue 是一个用于构建用户界面的渐进式框架. 构建用户界面, 就是基于数据构建用户的界面; 渐进式就是循序渐进的一个学习过程, 并不是一上来就什么都会的, 学一些用一些就可以完成很多的需求了.

![](../../../../_attachments/Pasted%20image%2020250704103125-20260209001318-riphyrg.png)

Vue 有两种使用方式:

1. 核心包开发: 局部的模块改造
2. 核心包+插件工程化开发: 整站开发

## 创建 Vue 示例

如果我们需要使用一个数据, 使用 Vue 来进行渲染, 第一步就是创建 Vue 示例. 另外, 我们需要引入这个 Vue 代码才能进行使用.

构建用户界面其实就是分为四个步骤:

1. 准备容器, 放需要渲染的东西
2. 引入包, 从官网引入开发版本的就可以了
3. 创建 Vue 实例: `new Vue()`
4. 指定配置项, 渲染数据
   1. el: 指定挂载点
   2. data: 提供数据

有思路了, 我们不妨直接按照上面的步骤, 创建一个页面试一试.

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Title</title>
</head>
<body>
<!--1. 需要准备一个容器 也就是Vue管理的范围-->
<div id="app">
    <!--在这里编写一些代码逻辑-->
    <!--4. 使用传入的数据-->
    {{ msg }}
</div>

<!--2. 引入包, 这里需要开发版本 不然没有代码提示-->
<!--可以直接下载一下这个文件, 速度更快一些-->
<!--<script src="https://cdn.jsdelivr.net/npm/vue@2.7.16/dist/vue.js"></script>-->
<script src="./js/vue.js"></script>

<!--3. 创建实例-->
<script>
    /*创建实例是在JS中写的 引入了就有构造函数了!*/
    const app = new Vue({
        /*需要使用两个配置项 el和data*/
        /*el 指定的是选择器, 指定管理的是哪个容器*/
        el: "#app",
        /*data 就是提供用于渲染的数据*/
        data: {
            msg: "Hello Lc"
        }
    })
</script>
</body>
</html>
```

现在打开页面, 已经成功地将数据渲染到页面上了!

![|102](../../../../_attachments/Pasted%20image%2020250522001536%201-20260209001318-bqb2tzk.png)

这里的双花括号中才可以拿到传入的数据, 否则不会进行渲染. 这里的双花括号其实就是下面的 [[#插值表达式]] 了.

## 插值表达式

本质就是一种 Vue 的模板语法, 利用表达式进行插值, 将数据渲染到页面中去.

> 表达式, 就是可以被求值的代码, JS可以得到返回值的东西

只要是表达式, 就可以渲染, 写法就是 `{{ 表达式 }}`.

不过这里有一些注意点:

1. 使用的数据必须在 data 中, 不能不存在
2. 支持的是表达式, 不是语句, 所以 `if`​, `for` 是不可以的
3. 不可以在标签的属性中使用 `{{}}` 插值语法

代码中, 还是一样的, 先准备刚才的内容. 随后, 我们提供一些数据, 使用插值表达式进行渲染:

```html
<div id="app">
    {{ name1 }}
    {{ name2 }}
    <p>{{ num1 + num2 }}</p>
    <p>num1 = {{ num1 }}</p>
    <p>num2 = {{ num2 }}</p>
    <!--三元表达式也是可以的-->
    <p>num1 > num2: {{ num1 > num2 ? "Yes" : "No" }}</p>
</div>
<script src="./js/vue.js"></script>
<script>
    const app = new Vue({
        el: '#app',
        /*提供一些数据 进行渲染*/
        data: {
            name1: 'lc',
            name2: 'yyt',
            num1: 10,
            num2: 20,
        }
    })
</script>
```

页面正常渲染啦!

![|215](../../../../_attachments/Pasted%20image%2020250522002617%201-20260209001318-vp8ybjc.png)

## 响应式特性

响应式, 其实指的就是只要数据变了, 那么视图都会进行更新, 纯自动的. 如何进行修改呢? 我们 data 中的数据都会自动的添加到实例上面, 所以直接通过 `object.name`​ 就可以获取数据; 同时也可以通过 `object.name = xxx` 来进行赋值.

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Title</title>
</head>
<body>
<div id="app">
    {{ msg }}
</div>
<!--尝试写一个按钮修改数据-->
<button id="btn">修改msg</button>
<script src="../js/vue.js"></script>
<script>
    const app = new Vue({
        el: '#app',
        data: {
            /*这里的数据已经是响应式的了 只要修改就会发生更新的效果*/
            msg: "Hello Yyt from lc"
        }
    })

    // 给按钮添加修改属性的方法
    document.getElementById('btn').addEventListener('click', () => {
        app.msg = "Good Job Lc!";
    })
</script>
</body>
</html>
```

点击按钮后, 发现数据直接更新了!

![|228](../../../../_attachments/GIF%202025-5-22%200-32-51%201-20260209001318-iz9d3vq.gif)

> [!success] 优点
> 我们只需要专注于数据逻辑就好, 渲染的事情我们不需要再过度担心.

这就是 Vue 的核心特性之一: **响应式**. 如果需要修改数据, 直接通过 `实例.属性名` 就可以进行修改以及访问了.

## 开发者工具

我们如果需要进行 Vue 开发, 可以直接安装一个开发者插件, 更好的进行开发.

直接在微软商店搜索 `Vue`​ 安装开发者工具即可, 随后**配置一下允许访问 Url**:

![|625](../../../../_attachments/Pasted%20image%2020250522003904%201-20260209001318-h7x1anw.png)

开发者工具就算安装完毕. 打开刚才的 Vue 页面, 在开发者工具中就能看到 Vue 的细节了:

![|600](../../../../_attachments/Pasted%20image%2020250522004003%201-20260209001318-nv01vky.png)

现在如果需要修改数据, 直接在下面进行修改即可, 这样就方便很多了.
