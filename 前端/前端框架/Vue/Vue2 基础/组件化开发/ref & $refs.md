## 介绍

我们可以使用 `ref`​ 以及 `$refs` 来获取 DOM 元素, 或者组件实例. 查找的范围是当前的组件内, 更加的精确以及稳定. 比如我们获取图表, 就可以使用 ref 来指定图表是什么, 然后直接获取这个图表进行配置.

基础语法, 其实就是给目标标签添加一个 ref 属性, 随后在恰当的时机, 使用 `this.$refs.xxx` 获取就好; 这里的恰当时机指的是至少等待 DOM 渲染完毕后.

## 获取 DOM

例如我有一个 echart 表格组件, 现在我想要挂载在一个盒子中. 为了防止类名冲突, 我们就可以直接使用 ref 进行数据的绑定了!

```html
<template>
  <div ref="myChart" class="base-chart-box">子组件</div>
</template>

<script>
import * as echarts from 'echarts'

export default {
  mounted() {
    // 基于准备好的dom，初始化echarts实例
    const myChart = echarts.init(this.$refs.myChart)
    // 绘制图表
    myChart.setOption({...})
  },
}
</script>
```

这样我们就不需要使用什么 `document.xxx` 来获取 DOM 元素了.

## 获取组件

我们有的时候, 组件中会存在一些方法, 我们可以直接使用 ref 来获取这个组件, 随后使用 $refs 来调用组件身上的一些方法, 进而实现一些功能.

比如我有一个输入框的表单, 我希望直接在外部获取输入后的整合好的信息. 子组件中只需要提供这样一个获取数据的方法就好.

```html
<script>
export default {
  name: "BaseCom",
  data() {
    return {
      name: "",
      age: 0,
    }
  },
  methods: {
    getInfo() {
      return {
        name: this.name,
        age: this.age
      }
    }
  }
}
</script>

<template>
  <div>
    <div>姓名: <input v-model="name" type="text"/></div>
    <div>年龄: <input v-model.number="age" type="number"/></div>
  </div>
</template>
```

随后, 父组件中, 直接使用 ref 指向这个组件, 就可以快速的通过 `this.$refs.xxx` 来调用组件身上的方法, 进入获取数据了!

![|275](../../../../../_attachments/GIF%202025-5-24%2013-39-52-20260209001318-c02c9by.gif)
