## defineOptions

因为我们有的时候, 需要写很多的, 并列的嵌套的东西, 但是现在的组合式 API 是没法创建平级属性的, 有的时候就会很麻烦. 所以, 我们可以使用这个宏函数, 来实现添加和 setup 平级的属性.

```html
<script setup>
// 我想要说明自己的名字是什么 可以配置额外选项
defineOptions({
  name: 'ComCounter',
  inheritAttrs: false
})
</script>
```

## defineModel

我们之前如果想要实现双向绑定, 则需要写很多东西, 比如定义 props, 然后定义 emits, 这是非常繁琐没有必要的. 于是就有了这个新的特性, 可以快速的帮助我们实现数据的双向绑定!

父组件和子组件中, 都提供一个输入框用来演示. 子组件中, 可以这么写:

> 这里的 `:value`​ 相当于绑定了一下数据, 另外 `@input` 实现了监听更改

```html
<script setup>
const inputText = defineModel({type: String})
</script>

<template>
  <div>子组件
    <input
        :value="inputText"
        @input="e => inputText = e.target.value"
    >
  </div>
</template>
```

随后, 父组件中, 只需要说明绑定的是什么, 然后传入需要绑定的值就行了.

```html
<script setup>
import ComSon from "@/components/ComSon.vue";
import {ref} from "vue";

/*定义一个输入的值 进行绑定*/
const inputText = ref('')
</script>

<template>
  <div>App组件 <input v-model="inputText"></div>
  <ComSon v-model:model-value="inputText"/>
</template>
```

现在就实现了双向数据绑定了!

![|325](../../../../_attachments/GIF%202025-5-30%2018-25-21-20260209002653-cr5dfo4.gif)
