## 什么是 mutations

为了修改数据, 这里需要使用到一个新的东西: mutations. 因为 Vuex 也是单向数据流, 我们不能直接修改仓库中的数据. mutations 其实是一个对象, 定义在 store 中, 与 state 平级. 对象里面可以提供一些方法, 这些方法都是用来修改 state 的方法.

## 基础使用

直接定义在 state 平级的地方, 按照配置项进行传递即可.

```js
// 创建仓库
const store = new Vuex.Store({
  state: {
    count: 0
  },
  // 定义mutations 进行数据的修改
  mutations: {
    // 需要增加count 就写一个方法
    addCount (state) {
      // 第一个参数就是state
      state.count++
    }
  }
})
```

随后, 在组件中使用提交的方式, 调用这个方法即可: `this.$store.commit('方法名称')`

```html
<template>
  <div>
    <h2>Son 1组件</h2>
    从Vuex中获取的值: <label>{{ $store.state.count }}</label>
    <br>
    <!--提交方法-->
    <button @click="$store.commit('addCount')">值 + 1</button>
  </div>
</template>
```

现在的加法已经可以正常运行了.

![|204](../../../../../_attachments/GIF%202025-5-26%2015-37-40-20260209001318-3pz41az.gif)

同理, 减法也实现, 并且调用对应的函数即可.

![|197](../../../../../_attachments/GIF%202025-5-26%2015-39-05-20260209001318-481zdat.gif)

## mutations 传参

刚才的数字变化都是写死的, 加一或者减一, 但是这样的效率不够高, 我们可以通过参数来判断需要加多少, 或者是减多少. 传参语法, 就是在 `commit` 的时候, 传递第二个参数作为调用函数的参数; 随后在 mutations 中, 第二个参数就是接收传递的内容.

比如我修改一下刚才的修改 count 的函数, 实现一个统一的方法: `setCount`, 模仿 React 的语法.

```js
mutations: {
  // 实现一个统一的count操作方法
  setCount (state, newValue) {
    state.count = newValue
  }
}
```

接下来, 增加就可以写成这样子:

```html
<button @click="$store.commit('setCount', $store.state.count + 1)">值 + 1</button>
```

至此, 效果顺利实现, 和之前没有任何区别, 并且使用起来更加方便, 不需要定义更多的函数了.

---

另外, 上面的输入框也可以调用这个方法, 进而修改数据:

```html
<input type="number" :value="$store.state.count" @change="handleChange"/>
```

方法中, 获取改变的值, 并且再次进行提交即可.

```js
methods: {
  handleChange (e) {
    // 进行数据的提交
    this.$store.commit('setCount', Number(e.target.value))
    // console.log('e', e)
  }
}
```

至此, 效果顺利实现.

![|211](../../../../../_attachments/GIF%202025-5-26%2015-53-51-20260209001318-kfacz7w.gif)

## mapMutations

它和 mapState 很像, 但是它可以将 mutations 中的方法提取出来, 映射在 methods 中. 我们直接使用展开运算符即可:

```js
methods: {
  // 使用解构 解析在methods中进而使用
  ...mapMutations(['setCount'])
}
```

下面使用的时候, 直接当作一个函数进行调用即可, 非常方便.

```html
<button @click="setCount(count + 1)">值 + 1</button>
```
