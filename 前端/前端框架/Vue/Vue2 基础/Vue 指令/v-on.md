> 注册事件

一般来说, 我们注册一个事件, 通常包含两个步骤:

1. 添加事件的监听
2. 提供逻辑处理的部分

所以 v-on 的语法也是差不多的, 基本语法为:

```js
v-on:事件名称="内联语句 or methods中的函数名"
```

## 内联语句基本使用

内联语句, 就是可执行代码, 比如一个按钮点击后, 执行一段 JS 代码. 这里直接实现一个简单的计数器出来. (使用的是点击事件)

```html
<div id="app">
    <!--显示数字的部分-->
    <h1>Number is {{ counter }}</h1>
    <!--提供两个按钮进行加减-->
    <!--使用v-on的基本语法 注册事件+内联语句-->
    <button v-on:click="counter--">-</button>
    <button v-on:click="counter++">+</button>
</div>
<script src="../js/vue.js"></script>
<script>
    const app = new Vue({
        el: '#app',
        data: {
            counter: 0
        }
    })
</script>
```

通过内联语句就可以实现效果了.

![|289](../../../../../_attachments/GIF%202025-5-22%209-04-01-20260209001318-ug9dfli.gif)

别的事件都是**完全可以**的!

## 简写形式

因为事件其实是写的非常多的, 如果每次都写会非常的麻烦. 所以 Vue 提供了一种语法糖:

```js
v-on:click="xxx"
// 等价于
@click="xxx"
```

我们通常来说都会使用 `@事件名` 的方式进行事件的注册.

## methods 中的函数名

内联语句虽然简单, 但是逻辑一旦复杂, 就变得难以维护. 所以我们需要使用函数; 函数需要定义在 `methods`​ 中! `methods`​ 其实是和 `data` 配置项的并列配置项, 专门用来提供方法.

弄一个更简单的例子: 切换文本的显示隐藏, 可以先实现点击按钮的绑定:

```html
<div id="app">
    <button @click="toggleIsShow">切换显示隐藏</button>
    <!--需要频繁切换 我们使用v-show-->
    <h1 v-show="isShow">Yyt And Lc</h1>
</div>
<script src="../js/vue.js"></script>
<script>
    const app = new Vue({
        el: '#app',
        data: {
            isShow: false
        },
        /*提供methods*/
        methods: {
            toggleIsShow() {
                // 直接写函数名称 没有前面的function关键字
                console.log("点击了")
            }
        }
    })
</script>
```

![|425](../../../../../_attachments/GIF%202025-5-22%209-12-15-20260209001318-or3aa7h.gif)

---

现在我们需要实现切换的效果, 但是这里需要注意: **模板语法中可以直接使用 isShow, 但是 JS 中不行!**  我们要访问的是上面的数据, 数据挂载到了 app 上面, 所以可以从 app 来获取!

```html
<script>
    /*isShow被挂载到了app上 所以通过app就可以访问 修改了*/
    const app = new Vue({
        el: '#app',
        data: {
            isShow: false
        },
        /*提供methods*/
        methods: {
            toggleIsShow() {
                // 切换显示隐藏
                app.isShow = !app.isShow;
            }
        }
    })
</script>
```

现在效果就成功实现了!

![|325](../../../../../_attachments/GIF%202025-5-22%209-15-09-20260209001318-9rb2gof.gif)

## 优化 methods

考虑到我们的 `app`​ 是定义出来的, 如果我们换了一个变量名, 比如 `app2`​, 那么所有的东西都需要更改, 非常的麻烦. Vue 中, **methods 中的方法的 this, 都会直接指向自己的 app**.

因此, 刚才的 app 可以直接改成 this, 完全不会出现问题!

```js
toggleIsShow() {
    // 切换显示隐藏
    this.isShow = !this.isShow;
}
```

## 调用传参

在 Vue 中, 我们也是可以通过传参来调用同一个函数的. 使用的时候直接传递参数就好, 不会出现直接调用一次函数的情况!

> React 中如果直接这么写, 函数会被直接调用, 但是 Vue 中改善了这一点, 所以 Vue 中就不需要函数柯里化了!

```html
<div id="app">
    <!--显示一下Counter-->
    <h2>Counter is {{ counter }}</h2>
    <!--调用有参数的函数-->
    <button @click="changeCounter(10)">+10</button>
    <button @click="changeCounter(-20)">-20</button>
</div>
<script src="../js/vue.js"></script>
<script>
    const app = new Vue({
        el: '#app',
        data: {
            counter: 0
        },
        methods: {
            /*定义一个可以传参的方法*/
            changeCounter(deltaCounter) {
                this.counter += deltaCounter;
            }
        }
    })
</script>
```

![|221](../../../../../_attachments/GIF%202025-5-22%209-23-47-20260209001318-xiwh0eg.gif)
