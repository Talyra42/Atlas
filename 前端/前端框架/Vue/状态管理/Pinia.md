### 什么是 Pinia

![](../../../../_attachments/Pasted%20image%2020250530183033-20260209002653-qhsinsv.png)

Pinia 是 Vue 的最新状态管理工具, 是 Vuex 的替代品, 官方更加推荐我们使用 Pinia 进行状态管理. 这个状态管理的优势就是比 Vuex 更加简单, 并且只要有 Vuex 的基础, 上手 Pinia 就会非常快了.

Pinia 去掉了 modules 的概念, 每一个 store 都是一个独立的模块. 并且, 配合 TS 后, 使用起来回更加友好, 提供更加可靠的类型推断.

同时, Pinia 的 actions 可以直接操作 state, 逻辑更加清晰.

### 添加到项目

在一开始创建项目的时候就可以配置 Pinia, 也可以手动的添加到项目当中:

```bash
yarn add pinia
# 或者使用 npm
npm install pinia
```

随后, 我们只需要创建一个 Pinia 实例, 并且挂载后就可以使用了. 来到 `main.js` 中, 书写如下代码:

```js
import {createApp} from 'vue'
import {createPinia} from 'pinia' // 导入Pinia
import App from './App.vue'

// 创建pinia实例
const pinia = createPinia()

const app = createApp(App)
app.use(pinia) // 挂载pinia
app.mount('#app')
```

这里拆分了一下 createApp, 不过其实是可以链式调用的.

### 基本语法

#### 定义数据

这个是一个状态管理工具, 所以还是创建 store 文件夹. 另外考虑到一个文件就是一个仓库, 所以直接定义一个 `counter.js` 出来:

![|157](../../../../_attachments/Pasted%20image%2020250530184121-20260209002653-a21e8zp.png)

我们直接使用组合式 API 的写法就行, Vue 2 的和 Vuex 使用一摸一样, 传递一个对象就好. 在组合式 API 中, 基本使用代码如下:

```js
import {defineStore} from "pinia";
import {ref} from "vue";

// 定义pinia 需要传入两个参数, 一个是仓库名称, 一个是箭头函数
export const useCounterStore = defineStore('counter', () => {
  // 可以声明数据和操作数据的方法 方法就是action
  // 另外也可以声明基于数据的计算属性, 也就是getters
  const count = ref(0)

  // 返回声明的数据即可
  return {
    count
  }
})
```

#### 访问数据

随后, 在需要使用数据的地方, 导入这个仓库并且使用.

```html
<script setup>
import ComSon from "@/components/ComSon.vue";
// 导入仓库
import {useCounterStore} from "@/store/counter.js";
// 得到仓库实例
const counterStore = useCounterStore()
// 输出看看
console.log(counterStore)
</script>
```

输出后, 可以找到刚才的数据:

![|425](../../../../_attachments/Pasted%20image%2020250530184619-20260209002653-oil8q4h.png)

那么我们就可以直接使用这两个数据了. (不要解构, 否则会失去响应式)

```html
<div>父组件 counter = {{counterStore.count}}</div>
```

![|187](../../../../_attachments/Pasted%20image%2020250530184717-20260209002653-5rh0zu4.png)

成功地进行了访问! 在子组件中一摸一样, 直接使用即可.

```html
<script setup>
import {useCounterStore} from "@/store/counter.js";

const counterStore = useCounterStore()
</script>

<template>
  <div>子组件 counter == {{ counterStore.count }}</div>
</template>
```

数据访问成功!

![|229](../../../../_attachments/Pasted%20image%2020250530184947-20260209002653-zuuoho6.png)

#### 修改数据

当然, 直接提供操作方法就好, 一个函数就是一个 action, 修改 `counter.js`

```js
import {defineStore} from "pinia";
import {ref} from "vue";

// 定义pinia 需要传入两个参数, 一个是仓库名称, 一个是箭头函数
export const useCounterStore = defineStore('counter', () => {
  // 可以声明数据和操作数据的方法 方法就是action
  // 另外也可以声明基于数据的计算属性, 也就是getters
  const count = ref(0)

  // 定义修改数据的方法
  const addCount = () => {
    count.value++
  }
  const subCount = () => {
    count.value--
  }

  // 返回声明的数据即可
  return {
    count,
    addCount,
    subCount
  }
})
```

随后, 在需要使用的地方, 调用 store 身上的方法即可.

```html
<template>
  <div>父组件 counter = {{ counterStore.count }}</div>
  <button @click="counterStore.subCount">-</button>
  <button @click="counterStore.addCount">+</button>
  <ComSon/>
</template>
```

至此, 数据已经可以正常的修改了, 并且所有使用的地方的数据都是响应式的!

![|207](../../../../_attachments/GIF%202025-5-30%2018-53-05-20260209002653-fujqr68.gif)

#### 计算属性

我们都知道, 之前有一个 getters, 可以获取经过一定计算的数据, 这里就没那么麻烦了, 直接使用 Vue 3 的计算属性即可.

```js
// 定义一个计算属性数据
const doubleCount = computed(() => count.value * 2)

// 返回声明的数据即可
return {
  doubleCount
}
```

随后, 就可以直接使用了, 一摸一样.

```html
<div>counter * 2 = {{ counterStore.doubleCount }}</div>
```

![|209](../../../../_attachments/GIF%202025-5-30%2018-58-20-20260209002653-arip59s.gif)

### 解构 store

#### storeToRefs

我们的 store 是不能随便的进行解构的. 一旦解构, 那么响应式就丢失了, 也就是修改后不会触发页面的修改. 如果希望解构后仍然保留响应式, 则可以使用这个方法来进行解构.

```html
<script setup>
import ComSon from "@/components/ComSon.vue";
import {useCounterStore} from "@/store/counter.js";
import {storeToRefs} from "pinia";

const counterStore = useCounterStore()

// 如果需要进行解构 并且保留响应式 则需要使用方法
const {count, doubleCount} = storeToRefs(counterStore)
</script>

<template>
  <div>父组件 counter = {{ count }}</div>
  <div>counter * 2 = {{ doubleCount }}</div>
  ...
</template>
```

现在, 就可以直接使用解构后的数据, 并且保留响应式了.

#### 方法解构

作为 actions, 其实是可以直接进行解构的, 不需要其他的方法来辅助. 至此, 完整的代码如下:

```html
<script setup>
import ComSon from "@/components/ComSon.vue";
import {useCounterStore} from "@/store/counter.js";
import {storeToRefs} from "pinia";

const counterStore = useCounterStore()

// 如果需要进行解构 并且保留响应式 则需要使用方法
const {count, doubleCount} = storeToRefs(counterStore)
// 方法直接解构即可
const {addCount, subCount} = counterStore
</script>

<template>
  <div>父组件 counter = {{ count }}</div>
  <div>counter * 2 = {{ doubleCount }}</div>
  <button @click="subCount">-</button>
  <button @click="addCount">+</button>
  <ComSon/>
</template>
```

这样的代码就简单很多, 并且效果完善了!

### 数据持久化

#### 基本配置

这里需要使用到一个插件: [Pinia Plugin Persistedstate](https://prazdevs.github.io/pinia-plugin-persistedstate/zh/)

首先, 安装一下这个包:

```bash
npm i pinia-plugin-persistedstate
```

随后, 在 `main.js` 中注册这个东西:

```js
import {createApp} from 'vue'
import {createPinia} from 'pinia'
// 导入Pinia持久化插件
import persist from 'pinia-plugin-persistedstate'
import App from './App.vue'

// 创建pinia实例并使用持久化插件
const pinia = createPinia().use(persist)

const app = createApp(App)
app.use(pinia) // 挂载pinia
app.mount('#app')
```

#### 使用

在需要持久化的模块中, 添加一个配置项即可. 比如上面的 Counter 模块, 可以在最后添加一个配置项:

```js
import {defineStore} from "pinia";
import {computed, ref} from "vue";

export const useCounterStore = defineStore('counter', () => {
	...;
}, {
  // 确认开启持久化
  persist: true
})
```

现在在页面中, 如果刷新页面, 就可以发现数据已经不会消失了!

![|325](../../../../_attachments/GIF%202025-5-30%2019-18-03-20260209002653-n3wj0v8.gif)

一行代码都没改, 就是加了一个插件, 已经实现数据的持久化了!
