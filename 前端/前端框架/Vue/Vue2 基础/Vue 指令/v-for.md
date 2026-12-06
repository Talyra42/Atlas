> 基于数据进行循环, 多次渲染元素

可以遍历很多数据, 比如数组以及对象. 语法如下:

```js
v-for = "(item, index) in 数组"
```

其实类似 python 的 for 循环, 或者 forEach. 其中的 item 就是数组的元素, index 就是数组的下标, index 可以省略. 直接使用案例会更加直观:

```html
<div id="app">
    <!--我希望根据数据来遍历列表-->
    <ul>
        <li v-for="(item, index) in fruits">{{ index }} -> {{ item }}</li>
    </ul>
</div>
<script src="../js/vue.js"></script>
<script>
    const app = new Vue({
        el: '#app',
        data: {
            fruits: ['苹果', '梨子', '桃子', '西瓜', '菠萝']
        },
    })
</script>
```

> 注意一下 我们的 li 出现了多次, 所以 v-for 是写在 li 上面的!

![|159](../../../../../_attachments/Pasted%20image%2020250522093921-20260209001318-40w5x6b.png)

## v-bind:key

如果我们进行一个列表的循环渲染, 那么每个列表项其实都是单独的东西. Key 就是 Vue 用来区分列表项的一个东西, 为了代码完整性以及避免莫名其表的 Bug, **必须**写上.

> v-for 的默认行为就是尝试原地修改元素, 如果我原本第一个存在一个样式, 那么样式将会轮换给接下来的对应元素.

每个 key 都是唯一的, 最简单的就是直接使用某个固定的, 不会改变的字段作为 Key; 不推荐使用 index 作为 key.

```html
<li v-for="(item) in arr" :key="item.id">
...
</li>
```

## 小案例

我有一个列表, 我希望能够通过按钮删除其中的数据. 具体细节见代码:

```html
<div id="app">
    <ul>
        <!--根据数据 构建列表-->
        <li v-for="(item) in students" :key="item.id">
            姓名: {{ item.name }}, 年龄: {{ item.age }}
            <!--提供删除按钮-->
            <button @click="deleteStudent(item.id)">删除</button>
        </li>
    </ul>
</div>
<script src="../js/vue.js"></script>
<script>
    const app = new Vue({
        el: '#app',
        data: {
            students: [
                {id: "01", name: "张三", age: 18},
                {id: "02", name: "李四", age: 19},
                {id: "03", name: "王五", age: 20},
            ]
        },
        methods: {
            /*定义删除学生的方法*/
            deleteStudent(id) {
                // 直接遍历 返回新的数据就好
                // 这里使用深拷贝防止问题
                let newStudents = JSON.parse(JSON.stringify(this.students));
                newStudents = newStudents.filter((item) => {
                    return item.id !== id;
                })
                // 更新数据
                this.students = JSON.parse(JSON.stringify(newStudents));
            }
        }
    })
</script>
```

很简单的, 我们的效果就实现出来了!

![](../../../../../_attachments/GIF%202025-5-22%209-48-56-20260209001318-da9h1r5.gif)
