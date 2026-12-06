> v-show 与 v-if 都是控制元素显示隐藏的指令, 但是 v-if 存在条件渲染.

v-show 的语法就是跟上一个 boolean 值, 真则显示, 假则隐藏; v-if 的语法差不多, 几乎是一摸一样的. 不妨还是在代码中试一试.

```html
<div id="app">
    <div v-show="flag">我是 v-show 控制的</div>
    <div v-if="flag">我是 v-if 控制的</div>
</div>
<script src="../js/vue.js"></script>
<script>
    const app = new Vue({
        el: '#app',
        data: {
            flag: true
        }
    })
</script>
```

显示起来其实没有区别, 但是这两个不可能一模一样. 查看一下结构层面的区别.

显示的时候, 结构层级如下:

![|339](../../../../../_attachments/Pasted%20image%2020250522005809-20260209001318-upzpqeq.png)

但如果改成隐藏, 结构层级则会变成如下:

![|475](../../../../../_attachments/Pasted%20image%2020250522005846-20260209001318-fqgx6j5.png)

由此可见, 两个东西的本质不一样. v-show 本质上控制的是 css 代码, v-if 则是在控制元素的创建以及移除. 因此, 我们一般把第一个叫做简单的显示隐藏, 第二个叫做条件渲染.

---

由此特性, 我们可以得到如下使用场景:

1. v-show 可以适用于频繁切换显示隐藏的场景, 防止节点不断创建和销毁, 导致卡顿
2. v-if 可以适用于不频繁切换显示隐藏的场景, 比如询问是否登陆这种
