> 给表单元素使用, 实现数据的双向绑定, 快速的获取和设置表单内容

双向数据绑定, 就是数据和视图进行绑定, 修改数据视图也变化, 修改视图数据也变化!

语法也非常简单:

```js
v-model="变量"
```

直接做一个模拟登陆的界面进行演示.

```html
<div id="app">
    账户: <input type="text" v-model="username"/><br/>
    密码: <input type="text" v-model="password"/><br/>
    <button>登陆</button>
    <button>重置</button>
</div>
<script src="../js/vue.js"></script>
<script>
    const app = new Vue({
        el: '#app',
        data: {
            /*提供两个变量 用户绑定*/
            username: "",
            password: ""
        },
        methods: {}
    })
</script>
```

写到这里, 数据已经实现双向绑定了. 可以在开发者工具中试试看:

![](../../../../../_attachments/GIF%202025-5-22%2013-08-14-20260209001318-7toi3x5.gif)

登陆的时候可以通过 methods 中的函数来获取数据; 重置只需要重置变量的值就可以实现效果了. 这里用到了 **双向绑定可以快速的获取已经设置表单的内容** 的特性.

![|450](../../../../../_attachments/GIF%202025-5-22%2013-24-32-20260209001318-oswjqi4.gif)

这就是 v-model 的双向数据绑定.
