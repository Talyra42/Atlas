## 定义 state

我们现在想要给这个仓库提供数据, 并且使用数据. 这里就需要提到一个东西了: state 对象, 我们在这个对象里面写需要共享的数据即可.

```js
// 创建仓库
const store = new Vuex.Store({
  state: {
    count: 0
  }
})
```

## 获取数据

如果需要获取数据, 还是需要先导入仓库; 随后可以通过 `$store.state.xxx` 来访问数据. 例如在组件 Son 1 中, 就可以使用如下语法获取 state 中的值.

```html
<template>
  <div>
    <h2>Son 1组件</h2>
    从Vuex中获取的值: <label>{{ $store.state.count }}</label>
    <br>
    <button>值 + 1</button>
  </div>
</template>
```

![|186](../../../../../_attachments/Pasted%20image%2020250526131031-20260209001318-q2oyzny.png)

不需要导入任何东西, 直接使用即可.

## mapState

例如刚才的 count, 我们如果需要进行渲染, 则需要使用 `$store.state.count`​, 这样写还是过于麻烦了, 为什么不想办法让它直接变成 `count` 呢? 这里就可以使用这个辅助函数来实现了.

```html
<script>
import { mapState } from 'vuex'

export default {
  computed: mapState({
    // 使用箭头函数 更快速
    count: state => state.count
  })
}
</script>
```

现在就可以直接使用 count 这个属性了.

```html
<h2>Son 1组件</h2>
从Vuex中获取的值: <label>{{ count }}</label>
<br>
```

> mapState 可以将 store.state 中的内容映射到 this 身上, 进而方便使用
