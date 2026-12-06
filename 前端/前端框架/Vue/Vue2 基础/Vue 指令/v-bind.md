> 它可以用来动态的设置 html 的标签属性, 比如 src, url, title ...

语法和 v-on 差不多, 这也解决了一开始的插值表达式不能写在标签属性中的问题.

```js
v-bind:属性名="表达式"
```

## 基础用法

表达式的结果会作为属性名, 交给标签. 使用案例如下:

```html
<div id="app">
    <!--提供一个标签-->
    <div v-bind:tag="tag">Hello See My Tags</div>
    <!--提供按钮 修改tag-->
    <button @click="tag += 'Cat'">Add Tags</button>
</div>
<script src="../js/vue.js"></script>
<script>
    const app = new Vue({
        el: '#app',
        data: {
            /*直接定义一个tag*/
            tag: "YytCat"
        },
        methods: {}
    })
</script>
```

![|625](../../../../../_attachments/GIF%202025-5-22%209-29-12-20260209001318-hovd6jv.gif)

当然, 如果需要使用, 那么下面也是需要定义的, 否则就无法使用, 报错啦.

## 简写形式

这个和 v-on 差不多, 使用的频率还是非常高的, 所以 Vue 官方也提供了简写的方式:

```js
v-bind:tag="xxx"
// 等效于下面这种 冒号需要保留
:tag="xxx"
```
