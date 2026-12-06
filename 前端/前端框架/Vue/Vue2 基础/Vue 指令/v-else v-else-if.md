> 辅助 v-if 进行条件判断

就和 JS 中的 else, else if 一样, 比如判断成绩, 判断年龄之类的地方都可以用到. 语法上, v-else 后面什么都不需要跟, 直接写就好; 但是 v-else-if 后面需要跟上条件, 和 v-if 一样.

唯一需要注意的是: **使用的时候需要紧挨着 v-if**. 使用示例如下:

```html
<div id="app">
    <!--需求 根据性别来显示对应的内容-->
    <div>性别为:
        <div v-if="gender === 1">男♂</div>
        <div v-else>女♀</div>
    </div>

    <!--另外 根据成绩判断需要显示什么-->
    <div>成绩等级为:
        <div v-if="score >= 90">A</div>
        <div v-else-if="score >= 80">B</div>
        <div v-else-if="score >= 70">C</div>
        <div v-else>D</div>
    </div>
</div>
<script src="../js/vue.js"></script>
<script>
    const app = new Vue({
        el: '#app',
        data: {
            gender: 1,
            score: 80
        }
    })
</script>
```

页面正常进行显示.

![|107](../../../../../_attachments/Pasted%20image%2020250522085914-20260209001318-lb3z6ph.png)
