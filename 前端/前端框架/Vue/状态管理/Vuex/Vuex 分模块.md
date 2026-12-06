## 为什么要分模块

因为 Vuex 使用的是单一状态树, 如果所有的状态都写在一个文件中, 会形成一个非常大的对象. 当应用程序变得非常复杂的时候, store 对象就会变得相当臃肿, 难以维护.

> 单一状态树就是所有东西都写在一个对象中

## 创建模块

我们的用户模块, 可以单独写在 user 模块中, 其他的同理. 这里我们就可以将刚才的 count 部分拆分到一个单独的模块中. 为了拆分模块, 我们需要创建一个新的文件夹: `modules/xxx.js`. 其中, 我们创建对应的 state, mutations, actions 以及 getters 部分, 最后默认导出所有即可.

这里创建一个 `count.js`, 作为一个模块, 其中可以写一些基础代码:

```js
/*
该文件为count的模块
 */
const state = {}
const mutations = {}
const actions = {}
const getters = {}

// 最后导出
export default {
  state,
  mutations,
  actions,
  getters
}
```

随后, 我们将原来 `main.js` 中的内容放进来:

```js
/*
该文件为count的模块
 */const state = {
  count: 0
}
const mutations = {
  // 实现一个统一的count操作方法
  setCount (state, newValue) {
    state.count = newValue
  }
}
const actions = {
  // 定义一个异步方法
  changeCountAction (context, num) {
    // 这里的context就是前后文 可以commit
    // 执行异步操作
    setTimeout(() => {
      context.commit('setCount', num)
    }, 1000)
  }
}
const getters = {}

// 最后导出
export default {
  state,
  mutations,
  actions,
  getters
}
```

## 使用模块中的数据

模块化后, 其实我们的数据使用就多了一层壳, 防止出现数据的混乱. 我们还是有两种方式来获取, 第一种就是 `$store.state.模块名.数据`, 以及对应的 getters 以及 mutations. 例如下面这样子:

```html
<h2>Son 1组件</h2>
    从Vuex中获取的值: <label>{{ $store.state.count.count }}</label>
<br>
```

如果需要使用 mapXXX 的方式, 则需要声明命名空间. 首先需要在导出的时候, 加上一个 namespaced:

```js
export default {
  namespaced: true,
  state,
  mutations,
  actions,
  getters
}
```

随后, 就可以使用子模块的映射了.

```html
<script>
import { mapState, mapMutations, mapActions } from 'vuex'

export default {
  computed: {
    // 进行子模块的映射
    ...mapState('count', ['count'])
  },
  methods: {
    // 使用解构 解析在methods中进而使用
    ...mapMutations('count', ['setCount']),

    // 解构actions
    ...mapActions('count', ['changeCountAction'])
  }
}
</script>
```

随后, 就可以正常进行使用了.
