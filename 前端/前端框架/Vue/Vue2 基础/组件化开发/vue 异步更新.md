在 Vue 中, 其实数据和视图是异步更新的. 因为如果只要有页面的东西发生变化就立马更新, 页面一旦复杂, 就会变得非常低效了.

所以 Vue 其实是等待一个时刻进行统一的更新.

可以想象这样一个场景, 点击按钮后, 隐藏按钮, 下面出现一个输入框并且自动聚焦在输入框中. 如果我们直接写简单的代码逻辑:

```html
<template>
  <div class="app">
    <div v-if="isShowEdit">
      <input type="text" v-model="editValue" ref="inp"/>
      <button>确认</button>
    </div>
    <div v-else>
      <span>{{ title }}</span>
      <button @click="handleEdit">编辑</button>
    </div>
  </div>
</template>

<script>
export default {
  data() {
    return {
      title: '大标题',
      isShowEdit: false,
      editValue: '',
    }
  },
  methods: {
    handleEdit() {
      // 首先 显示输入框
      this.isShowEdit = !this.isShowEdit;
      // 然后获取焦点
      this.$refs.inp.focus();
    }
  },
}
</script>
```

网页中查看, 尝试点击按钮:

![](../../../../../_attachments/GIF%202025-5-24%2015-31-16-20260209001318-u6x25lp.gif)

可以看到, 点击后并没有成功地进行自动聚焦, 并且控制台是有报错的, 找不到对象.

---

为了解决这个问题, 我们可以使用一个东西: `$nextTick`. 作用就是等待 DOM 更新后, 再触发对应的内容. 语法其实就是在调用聚焦 focus 的时候, 传入一个回调函数, 回调函数中写 DOM 更新后的逻辑即可.

```js
handleEdit() {
  // 首先 显示输入框
  this.isShowEdit = !this.isShowEdit;
  // 然后获取焦点
  this.$nextTick(() => {
	this.$refs.inp.focus();
  })
}
```

现在回到网页, 已经可以成功地自动聚焦了!

![|375](../../../../../_attachments/GIF%202025-5-24%2015-35-36-20260209001318-hmx4lgq.gif)

> setTimeout 可以吗?
>
> 可以, 但是我们不知道 DOM 需要渲染多久, 时间是不精准的
