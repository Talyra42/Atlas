## 什么是 actions

我们如果需要发送请求, 或者是执行一些异步操作, 则需要使用 actions. 因为 **mutations 是不能使用异步的, 只能同步.**  这里就需要使用到 actions 了.

另外, 如果需要调用 actions, 则和 React 一样, 需要使用 dispatch 方法来调用. 例如还是刚才的案例, 但是我希望点击按钮后 1 秒再增加.

## 基础使用

首先, 提供 actions 方法:

```js
// 提供actions
actions: {
  // 定义一个异步方法
  changeCountAction (context, num) {
    // 这里的context就是前后文 可以commit
    // 执行异步操作
    setTimeout(() => {
      context.commit('setCount', num)
    }, 1000)
  }
}
```

接下来使用的时候, 使用 dispatch 进行函数的调用.

```html
<button @click="$store.dispatch('changeCountAction', count + 5)">1秒后增加5</button>
```

查看页面, 一秒后增加已经实现,.

![|234](../../../../../_attachments/GIF%202025-5-26%2016-13-25-20260209001318-pe9xsje.gif)

## mapActions

同理, 既然前面的都有对应的 map 辅助函数, 那么 actions 也是有的, 这里的映射会将 actions 中的方法映射在 methods 中, 和 mapMutations 是一样的.

```js
methods: {
  // 使用解构 解析在methods中进而使用
  ...mapMutations(['setCount']),

  // 解构actions
  ...mapActions(['changeCountAction'])
}
```

调用的时候直接调用函数就好, 不需要再 dispatch 了.

```html
<button @click="changeCountAction(count + 10)">调用解构的actions +10</button>
```

![|350](../../../../../_attachments/GIF%202025-5-26%2016-17-02-20260209001318-5yn7tog.gif)

使用效率得到了显著提升.
