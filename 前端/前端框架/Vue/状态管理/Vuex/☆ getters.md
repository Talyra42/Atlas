## getters 是什么

除了 state 之外, 我们还需要从 state 中派生出一些状态, 这些状态是依赖 state 的, 这个时候就会用到 getters 了. 例如, 我现在有一个数组, 但是我想要得到大于等于 10 的数据数组.

getters 的定义也是和 state 并列的, 其中存放很多的函数, 函数名就是数据名, 传入一个 state 参数. 另外这个函数必须有返回值, 和计算属性很像.

使用的时候, 可以通过辅助函数访问, 或者是使用 store 直接访问.

## 基础使用

我们提供给一个数组, 随后再 getters 配置项中, 按照想法来处理数据:

```js
// 提供getters
getters: {
  // 计算属性是不能随便修改的 只有获取, 没有设置
  filterList (state) {
    // 第一个参数就是state 并且有返回值
    return state.list.filter(item => {
      return item >= 5
    })
  }
}
```

随后, 可以直接在组件中进行使用:

```html
<div>数组数据为: {{ $store.getters.filterList }}</div>
```

渲染出来的就是处理后的数据了:

![|237](../../../../../_attachments/Pasted%20image%2020250526163128-20260209001318-ksszwlk.png)

## mapGetters

也是一样的, 可以将数据进行解构, 方便使用. 在该组件的 computed 中, 进行解构:

```html
<script>
// 引入
import { mapGetters } from 'vuex'

export default {
  computed: {
    // 解构
    ...mapGetters(['filterList'])
  }
}
</script>
```

随后, 使用的时候直接使用这个值就可以了.

```html
<div>数组数据为: {{ filterList }}</div>
```

效果正常显示.
