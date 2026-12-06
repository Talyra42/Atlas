> 动态的将 HTML 渲染到对应标签的 innerHTML 中

就直接拿上面的东西举例. 我们来到代码中, 使用一下这个指令标签. 假如我现在有一些 HTML 标签的字符串, 我希望能够渲染到页面上, 我们可能会这么写:

```html
<div id="app">
    <!--  我希望能够解析data的内容 作为一个标签  -->
    {{ msg }}
</div>
<script src="../js/vue.js"></script>
<script>
    const app = new Vue({
        el: '#app',
        data: {
            msg: `
        <h1>Hello World</h1>
        `
        }
    })
</script>
```

然而效果却是这样的:

![|325](../../../../../_attachments/Pasted%20image%2020250522004759%201-20260209001318-qrmezy1.png)

这个时候, 我们就可以使用 `v-html` 指令了.

```html
<div id="app">
    <!--  我希望能够解析data的内容 作为一个标签  -->
    <div v-html="msg"></div>
</div>
```

现在该 HTML 标签已经成功地渲染到页面上了.

![|350](../../../../../_attachments/Pasted%20image%2020250522005145-20260209001318-fws4f37.png)
