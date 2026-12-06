## 什么是计算属性

计算属性, 就是基于现有数据, 计算出来的新的属性. 依赖的数据一旦变化, 自动重新计算.

## 计算属性语法

计算属性**声明在 computed 配置项**中, 一个计算属性对应一个函数. 使用的时候和普通的属性使用是一样的, 直接 `{{属性名}}` 即可.

例如下面这个示例, 我希望能够显示当前物品的总个数, 就可以使用计算属性.

```html
<div id="app">
    <ul>
        <li v-for="(item) in list">{{ item.name }}有 {{ item.num }} 个</li>
    </ul>
    <!--注意 计算属性是不需要按照函数调用的方式来写的!-->
    <!--引入计算属性本质上是一个属性-->
    总共有 {{ totalCount }} 个物品
</div>
<script src="https://cdn.jsdelivr.net/npm/vue@2/dist/vue.js"></script>
<script>
    const app = new Vue({
        el: '#app',
        data: {
            list: [
                {id: 1, name: '篮球', num: 3},
                {id: 2, name: '音乐', num: 5},
            ]
        },
        /*计算属性 需要写在另外一个配置项里面*/
        computed: {
            /*一个计算属性的定义方法就是一个函数*/
            totalCount() {
                /*直接返回这个属性的值就好*/
                let res = 0;
                /*遍历数据 计算*/
                this.list.forEach((item) => {
                    res += item.num;
                })
                return res;
            }
        }
    })
</script>
```

![|191](../../../../_attachments/Pasted%20image%2020250522190326-20260209001318-bpcc2tr.png)

数据成功进行渲染了!

## computed 和 methods 对比

computed 更加侧重于属性的值, 比如对某一个特征的一些数据进行统计; 而方法更加侧重于逻辑运行, 比如点击一个按钮后执行哪些操作, 跳转页面, etc.

另外, 两者的语法不一样:

1. computed 属性:
   1. 写在 computed 配置项中
   2. 作为属性直接使用: `this.计算属性`​, `{{计算属性}}`
2. methods 方法:
   1. 写在 methods 配置项中
   2. 作为方法需要调用: `this.方法名()`​, `{{方法名()}}`​, `@事件="方法名"`

> [!tip]
> 计算属性会对结果进行缓存, 如果需要重复读取, 就会读取缓存, 进而提升效率
>
> 如果依赖的属性变化了, 才会进行重新计算, 并且**再次进行缓存**.

## 计算属性的完整写法

作为属性, 我们应该是可以获取也可以进行设置的. 无论如何, 我们应该知道: **默认的计算属性只能访问, 不能修改**. 因为它毕竟是一个方法返回的内容.

但是我们还是有办法的, 对象属性写成一个对象, 并且有两个方法. 完整的写法如下:

```js
computed: {
	计算属性名: {
		get(){
			获取属性的代码逻辑;
			return 结果;
		},
		set(修改的值){
			修改属性的代码逻辑;
		}
	}
}
```

我接下来有一个需求, 计算两个数字的和, 并输出.

```html
<div id="app">
    <h3>num1 is {{ num1 }}</h3>
    <h3>num2 is {{ num2 }}</h3>
    <h3>num1 + num2 is {{ total }}</h3>
    <!--实现输入一个和 进行修改-->
</div>
<script src="https://cdn.jsdelivr.net/npm/vue@2/dist/vue.js"></script>
<script>
    const app = new Vue({
        el: '#app',
        data: {
            num1: 10,
            num2: 20
        },
        computed: {
            /*实现求和的计算属性*/
            total() {
                return this.num1 + this.num2;
            }
        },
        methods: {}
    })
</script>
```

![|228](../../../../_attachments/Pasted%20image%2020250522191721-20260209001318-pin15wi.png)

这样的代码非常简单; 但是我现在希望能够输入和, 并且平均分给两个数字! 这里我就需要使用到计算属性的完整写法了!

```html
<div id="app">
    <h3>num1 is {{ num1 }}</h3>
    <h3>num2 is {{ num2 }}</h3>
    <h3>num1 + num2 is {{ total }}</h3>
    <!--实现输入一个和 进行修改-->
    <!--这里使用. 来规定输入的是数字 否则就是字符串了-->
    <input type="number" v-model.number="new_sum"/>
    <button @click="()=>{total = new_sum}">更改</button>
</div>
<script>
    const app = new Vue({
        el: '#app',
        data: {
            num1: 10,
            num2: 20,
            /*新的计算和*/
            new_sum: 0
        },
        computed: {
            /*实现求和的计算属性*/
            total: {
                get() {
                    return this.num1 + this.num2;
                },
                /*实现设置计算属性的方法*/
                set(newSum) {
                    this.num1 = newSum / 2;
                    this.num2 = newSum - this.num1;
                }
            }
        },
        methods: {}
    })
</script>
```

至此, 计算属性的修改已经正常实现!

![|384](../../../../_attachments/GIF%202025-5-22%2019-23-10-20260209001318-69e01ls.gif)
