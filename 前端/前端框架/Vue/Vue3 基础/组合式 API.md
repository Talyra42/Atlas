## 介绍

组合式 API, 其实就是一系列的函数, 其中有各种的函数逻辑. 并且, 如果需要写组合式 API, 就必须要写 `setup` 作为标识.

## setup 选项

### 执行时机

setup 其实也是一个选项. 在 Vue 2 的选项式中, 我们可以这样来写一个 setup, 它会在 beforeCreate 前面进行调用, 非常的早.

这里清空一下 App 中的代码, 删除其他的东西, 直接开始书写.

```html
<script>
export default {
  setup() {
    console.log('setup 调用')
  },
  beforeCreate() {
    console.log('before Create调用')
  }
}
</script>

<template>
  Hello
</template>
```

查看控制台输出:

![|203](../../../../_attachments/Pasted%20image%2020250530144009-20260209002653-emxtjhp.png)

可以看到, 执行的比 beforeCreate 都要早! 也因为没有实例, 所以压根没有 this 的指向. (其实这是好事, 因为不需要纠结 this 是什么了!)

### 创建 & 使用数据

我们可以在 setup 中创建数据或者函数, 但是**需要 return 才能使用**. 如果没有 return, 则会报错:

![](../../../../_attachments/Pasted%20image%2020250530144516-20260209002653-3oybig5.png)

所以, 必须要 **return**, 可以理解为暴露出去才可以正常使用.

```html
<script>
export default {
  setup() {
    // 数据
    const message = 'Hello Vue3!'
    // 函数
    const logMessage = () => {
      console.log(message)
    }
    // 暴露出去
    return {
      message,
      logMessage
    }
  }
}
</script>

<template>
  <!--尝试直接使用setup中的数据-->
  <div>message is {{ message }}</div>
  <button @click="logMessage">调用函数</button>
</template>
```

至此, 页面效果输出正常!

![|450](../../../../_attachments/Pasted%20image%2020250530144702-20260209002653-7vy21na.png)

### setup 语法糖

每次都需要 return 还是太复杂了, 所以为什么不简单一些呢? 其实在 Vue 3 中, 我们更加推荐直接在 script 标签后面加一个 setup, 一次性直接暴露其中的所有数据和函数.

```html
<script setup>
// 数据
const message = 'Hello Vue3!'
// 函数
const logMessage = () => {
  console.log(message)
}
</script>
```

现在, 页面上的数据和函数都可以正常访问, 简单多了!

---

其实 setup 语法糖的原理就是创建了一个 `__sfc__` 对象, 这个对象中储存了所有的数据, 并且会自动 return 其中的内容, 进而简化写代码的量, 提升效率.

## reactive 和 ref 函数

在 Vue 中, 默认的数据都不是响应式的. 只有通过 reactive 或者 ref 函数创建的数据才具有响应式的特征. 比如如下代码, 创建一个计数器, 以及对应的加减法按钮:

```html
<script setup>
//定义Counter
let counter = 0
// 定义修改变量的方法
const setCounter = (newValue) => {
  counter = newValue
  console.log(`new Counter is ${counter}`)
}
</script>

<template>
  <button @click="setCounter(counter - 1)">-</button>
  <span>{{ counter }}</span>
  <button @click="setCounter(counter + 1)">+</button>
</template>
```

尝试查看一下效果:

![|300](../../../../_attachments/GIF%202025-5-30%2015-02-51-20260209002653-ak4uomi.gif)

可以发现, 数据发生了变化, 但是页面没有发生变化. 所以, 我们需要使用 reactive 或者 ref 函数来实现响应式. 对于 ref 来说, 直接传入值就好.

使用的时候:

- 页面中直接写 counter 即可.
- 代码中需要使用 `counter.value` 来获取, 或者操作其中的值.
- 需要**导入** ref 或者 reactive 函数

```html
<script setup>
// 引入ref
import {ref} from 'vue'

//通过ref定义Counter
let counter = ref(0)
// 定义修改变量的方法
const setCounter = (newValue) => {
  counter.value = newValue
  console.log(`new Counter is ${counter.value}`)
}
</script>

<template>
  <button @click="setCounter(counter - 1)">-</button>
  <span>{{ counter }}</span>
  <button @click="setCounter(counter + 1)">+</button>
</template>
```

至此, 已经实现响应式了.

![|82](../../../../_attachments/GIF%202025-5-30%2015-05-33-20260209002653-p2z5sma.gif)

---

对于 reactive 来说, 需要传入一个对象类型的数据, 而 ref 是通用的, 可以传入对象, 也可以传入简单类型. 使用如下:

```html
<script setup>
// 引入ref
import {reactive} from 'vue'

//通过ref定义Counter
const counter = reactive({
  count: 0
})

// 定义修改变量的方法
const setCounter = (newValue) => {
  counter.count = newValue
}
</script>

<template>
  <button @click="setCounter(counter.count - 1)">-</button>
  <span>{{ counter.count }}</span>
  <button @click="setCounter(counter.count + 1)">+</button>
</template>
```

使用起来麻烦了一些, 需要套一个对象, 不过不需要 `.value` 来获取其中的值.

总结来说:

1. reactive 和 ref 都可以生成响应式数据
2. reactive 不能处理简单类型的数据, 必须是一个对象
3. ref 支持更好, 但是必须通过 `.value` 访问修改
4. ref 的内部基于 reative 实现
5. 实际工作中, 推荐使用 ref

## computed 函数

计算属性其实也应该和原来的属性在一起, 那么我们就可以使用 `computed` 函数来得到计算属性了. 计算属性的思想和 Vue 2 完全一致, 但是组合 API 下的写法变了.

1. 导入 computed 函数
2. 传入回调函数, 获取基于响应式的计算后的值

还是基于刚才的代码, 我希望获取两倍的数据, 就可以使用计算属性:

```html
<script setup>
import {computed, ref} from 'vue'

const counter = ref(0)

const setCounter = (newValue) => {
  counter.value = newValue
}

// 创建一个计算属性
const doubleCounter = computed(() => {
  return counter.value * 2
})

</script>

<template>
  <button @click="setCounter(counter - 1)">-</button>
  <span>{{ counter }}</span>
  <button @click="setCounter(counter + 1)">+</button>
  <!--使用计算属性-->
  <strong>两倍为: {{ doubleCounter }}</strong>
</template>
```

使用的时候还是一样的, 直接按照属性来写就好.

![|221](../../../../_attachments/GIF%202025-5-30%2015-16-13-20260209002653-d0lkhhp.gif)

> 可写的计算属性, get 和 set 呢?
>
> 和 Vue 2 完全一致, 直接将里面改写一下, 传入一个对象即可.

```js
// 可写的计算属性
const doubleCounter = computed({
  get: () => counter.value * 2,
  set: (newValue) => {
    counter.value = newValue / 2
  }
})

const handleBlur = (event) => {
  doubleCounter.value = +event.target.value
}
```

现在这个计算属性就是可写的了.

![|425](../../../../_attachments/GIF%202025-5-30%2015-21-08-20260209002653-vxwnmfg.gif)

> 注意:
>
> 1. 计算属性中不应该出现副作用, 比如异步请求或者 DOM 操作
> 2. 避免直接修改计算属性的值, 一般计算属性就是只读的

watch 函数

和 Vue 2 的作用完全一致, 可以侦听一个或者多个数据的变化, 和 computed 一样, 只是语法发生了变化.

多了两个额外的参数: immediate 和 deep, 代表立即执行和深度监视.

### 侦听单个数据

对于单个数据来说, 我们可以按照下面的这种来监听数据:

```html
<script setup>
import {ref, watch} from "vue";

const counter = ref(0);

// 监听数据的变化, 并且添加一个执行的回调函数
watch(counter, (newValue, oldValue) => {
  console.log(`old: ${oldValue}, new: ${newValue}`)
  console.log('counter变化了哦!')
})
</script>

<template>
  <h1>{{ counter }}</h1>
  <button @click="counter--">-1</button>
  <button @click="counter++">+1</button>
</template>
```

可以拿到新的值和老的值, 并且根据需要做需要做的事情. 这里面就适合做一些副作用的事情.

### 侦听多个数据

如果想要监听多个数据, 差不多, 不过第一个参数是一个数组, 第二个参数就是传入一个回调函数, 函数的每个参数都是一个数组, 代表新值和老值.

```html
<script setup>
import {ref, watch} from "vue";

const counter = ref(0);
const time = ref('1')

// 监听数据的变化, 并且添加一个执行的回调函数
watch([counter, time], ([newCounter, newTime], [oldCounter, oldTime]) => {
  console.log('time或者counter变了!')
  console.log(`${newCounter} -> ${oldCounter}`)
  console.log(`${newTime} -> ${oldTime}`)
})
</script>

<template>
  <h1>{{ counter }}</h1>
  <button @click="counter--">-1</button>
  <button @click="counter++">+1</button>
  <button @click="time += '1'">Time + 1</button>
</template>
```

第一个数组中存储的都是新的值, 第二个数组中存储的都是旧的值.

![|188](../../../../_attachments/Pasted%20image%2020250530155326-20260209002653-7duae8l.png)

### 额外配置项

对于函数来说, 我希望进入页面就执行, 或者需要深度监视, 都可以写在 watch 函数的第三个参数中, 作为一个对象进行传递即可.

```html
<script setup>
import {ref, watch} from "vue";

const counter = ref(0);
watch(counter, (newValue) => {
  console.log(`new value is ${newValue}`)
}, {
  // 进入页面立刻执行
  immediate: true,
  // 深度监视
  deep: true
})
</script>

<template>
  <h1>{{ counter }}</h1>
  <button @click="counter--">-1</button>
  <button @click="counter++">+1</button>
</template>
```

现在, 已进入页面就会触发回调, 并且是深度侦听的.

![|190](../../../../_attachments/Pasted%20image%2020250530155645-20260209002653-j62ggom.png)

### 精确侦听某个属性

我现在有一个需求, 我希望一个对象的某个数据发生变化的时候, 我才调用侦听的函数, 应该怎么做呢? 这里需要用一个固定的语法: 第一个参数写: `() => 对象.xxx.需要侦听的值`

现在开始, 就实现了只侦听这一个数据了.

```html
<script setup>
import {ref, watch} from "vue";

// 创建一个对象
const info = ref({
  name: 'yyt',
  age: 18
})

// 深度侦听某个属性
watch(() => info.value.age, (newVal) => {
  // 这样就侦听成功了
  console.log(`age变化了! 现在是 ${newVal}`)
})
</script>

<template>
  <div>{{ JSON.stringify(info) }}</div>
  <button @click="info.name = 'lc'">改name</button>
  <button @click="info.age = 19">改age</button>
</template>
```

上面的代码, 只有改变 Age 才会调用侦听器.

![|274](../../../../_attachments/Pasted%20image%2020250530160132-20260209002653-4qmc70r.png)

## provide 和 inject 函数

这两个东西可以跨层级的, 向任意的底层组件传递数据和方法, 实现跨层级的组件通信. 相比 Vue 2, 这个东西使用起来更加方便一些.

比如我现在有 A->B->C 组件, 跨层级, 我的 A 想要拿到 C 的数据, 就可以使用跨层级的形式来传递了. 这个语法非常的简单:

```js
// 在顶层组件中 我可以提供数据
provide('key', 顶层组件中的数据)

// 底层任意组件中, 都可以通过这个key来获取
const message = inject('key')
```

在顶层组件中, 可以准备数据, 并且进行 provide.

```html
<script setup>
import ComA from "@/components/ComA.vue";
import {provide, ref} from "vue";

// 准备一个数据
const count = ref(0)

// 进行传递
provide('main-count', count)
</script>

<template>
  <div>我是顶层组件, count is {{ count }}</div>
  <button @click="count--">-</button>
  <button @click="count++">+</button>
  <hr/>
  <ComA/>
</template>
```

随后, 子组件中, 都可以访问到了.

```html
<script setup>
import ComB from "@/components/ComB.vue";
// 可以直接接收数据
import {inject} from "vue";

const count = inject('main-count')
</script>

<template>
  <div>我是A组件, count is {{ count }}</div>
  <ComB/>
</template>
```

同时, 数据是同步的!

![|325](../../../../_attachments/GIF%202025-5-30%2018-02-20-20260209002653-j7jkbbn.gif)

那么, 我们尝试嵌套多层, 并且尝试修改一下:

```html
<script setup>
import {inject} from "vue";

const count = inject('main-count')
</script>

<template>
  <div>我是C组件, 在B的里面, count is {{ count }}</div>
  <button @click="count++">C尝试修改count + 1</button>
</template>
```

查看效果如何:

![|325](../../../../_attachments/GIF%202025-5-30%2018-03-09-20260209002653-3ifpsv0.gif)

可以进行修改! 这就是 provide 和 inject 的强大之处.

## 生命周期 函数

写法有一些差异, 不过大差不差其实, 所有的对应的钩子函数前面都多了一个 `on`​ , 并且 `created`​ 和 `beforeCreated`​ 被归类在了 `setup` 函数中. 比如进入页面就发送请求, 就可以放在 setup 中. 这里的意思就是直接写就好.

剩下的, 比如 `mounted`​ 周期函数, 就可以写在 `onMounted` 中进行调用. 只要调用对应的函数, 就是调用的生命周期函数. 调用语法如下:

```html
<script setup>
import {onBeforeMount, onMounted} from "vue";

onMounted(() => {
  console.log('Mounted生命周期')
})

onBeforeMount(() => {
  console.log('beforeMounted调用')
})
</script>
```

输出如下, 就算顺序不对, 效果也是正确的!

![|183](../../../../_attachments/Pasted%20image%2020250530161017-20260209002653-0am3i5m.png)

另外, 生命周期函数可以多次调用, 完全不会冲突, 而是按照顺序依次执行. 这样就可以把一个部分的东西写在一起, 方便维护代码.
