我们的路由可能点击后, 是需要有一个颜色变化的, 但是需要更多的 JS 代码来实现. 我们不如直接使用 VueRouter 提供好的一个东西: `router-link`, 这是另外一个提供好的全局组件.

## 基本使用

使用的时候, 正常按照标签的方式写, 不过 href 变成了 to, 其他的一摸一样.

```html
<template>
  <div>
    <div class="header">
      <!--使用的时候 to必须要写 否则报错-->
      <router-link to="/find">发现音乐</router-link>
      <router-link to="/my">我的</router-link>
      <router-link to="/friend">朋友</router-link>
    </div>
    <router-view></router-view>
  </div>
</template>
```

点击后, 可以看到自动的添加了一些类名:

![|500](../../../../../_attachments/Pasted%20image%2020250525142710-20260209001318-4ol0y98.png)

我们不妨直接实现其中的类名:

```css
.router-link-active {
  color: cornflowerblue;
}
```

现在查看页面, 点击后已经出现高亮效果了!

![|475](../../../../../_attachments/GIF%202025-5-25%2014-28-52-20260209001318-tooscwu.gif)

这就是导航链接 (声明式导航).

## 两个类名

刚才可以看到, 其实它加了两个类名. 其中一个有 exact 字样, 这就代表这是精准匹配用的. 比如说, 如果现在我的路由是: `/home/a`​ 或 `/home/b` 之类的, 那么普通的高亮都会亮; 但是如果设置的是 exact, 则只有完全匹配才会高亮, 否则无效.

一般来说, 我们使用的都是模糊匹配的, 这里就不做演示了.

## 自定义匹配类名

毕竟官方提供的类名很长, 我们有的时候可能就是希望使用一个 `active` 来代表. 这个时候, 我们就可以在配置路由对象的时候, 与 routes 并列的配置两个类名了.

```js
// 创建路由对象
const router = new VueRouter({
    // 通过数组包对象的格式 配置路由 '们'
    routes: [],
    // 配置类名
	linkActiveClass: 'active',
	linkExactActiveClass: 'active-exact'
})
```

现在, 我们就可以使用简单的类名来实现效果了.

![|575](../../../../../_attachments/Pasted%20image%2020250525143718-20260209001318-3z2wh5c.png)

使用的时候自然, 只需要设置 `.active`​ 类名或者 `.active-exact` 即可.

## 跳转传参

我们有的时候会希望, 点击链接后, 将我们的数据发送出去, 进而请求对应的内容. 这里就需要进行传参了! 路由传参有两种: 查询参数传参以及动态路由传参.

### 查询参数传参

查询参数, 其实就是浏览器路径后面的那一串 `?xxx=yyy`​ 之类的东西. 我们只需要在路径的后面加上就可以进行传参了. 传递参数后, 我们可以使用 `$route.query.参数名` 来获取.

可以先提供一个搜索的路径:

```html
<template>
  <div>
    <div id="app">
      <!--提供两个查询链接-->
      <router-link to="/search/?name=yyt">yyt</router-link>
      <router-link to="/search/?name=lc">lc</router-link>
    </div>
    <!--显示路由组件-->
    <router-view></router-view>
  </div>
</template>

<style scoped>
#app {
  width: 100%;
  display: flex;
  justify-content: space-around;
}

a {
  color: white;
  font-size: larger;
  font-weight: bold;
  background-color: cornflowerblue;
  text-decoration: none;
}
</style>
<script setup lang="ts">
</script>
```

随后, 在路由组件 Search 中, 接收参数, 并且显示出来.

```html
<template>
  <div>我是Search组件. Name为: {{ $route.query.name }}</div>
</template>
```

现在, 数据已经可以拿到了!

![|450](../../../../../_attachments/GIF%202025-5-25%2014-52-31-20260209001318-zrxoon4.gif)

如果想在 JS 中获取, 加一个 this 就可以直接获取并且进行访问了.

### 动态路由传参

简单说, 就是路由规则中, 有一些东西是动态的. 我们在配置动态路由的时候, 语法如下:

```js
routes: [
	{
		path: '/search/:words'.
		component: Search
	}
]
```

多了一个 `:`, 这个冒号就是动态路由了. 这里可以匹配多个路径, 只要 words 存在就可以顺利匹配. 随后, 跳转的时候, 就可以直接按照路由的方式传递参数值了, 效率高一些.

可以使用 `$route.params.参数名` 来获取传入的参数内容.

代码中, 还是上面的案例, 我们修改一下路由的配置:

```js
const router = new VueRouter({
    routes: [
        {path: '/search/:words', component: VSearch}
    ]
})
```

现在, 在跳转的时候, 修改跳转的规则:

```html
<template>
  <div>
    <div id="app">
      <router-link to="/search/yyt">yyt</router-link>
      <router-link to="/search/lc">lc</router-link>
    </div>
    <router-view></router-view>
  </div>
</template>
```

最后, 就可以接收传入的参数了.

```html
<div>我是Search组件. Name为: {{ $route.params.words }}</div>
```

效果实现了!

![|500](../../../../../_attachments/GIF%202025-5-25%2021-02-29-20260209001318-2gl39ow.gif)

> 什么时候使用对应的传参方法?
>
> 如果参数较多, 可以考虑查询参数; 如果参数少, 可以使用动态路由传参

### 动态路由参数可选符

我们如果在刚才的案例中, 直接访问 search, 可以看到页面中是啥都没有的.

![|425](../../../../../_attachments/Pasted%20image%2020250525210548-20260209001318-vzsw5gg.png)

这个时候, 我们就需要配置一下路由是**可选的**了. 只需要修改路由部分, 加一个问号就好:

```js
const router = new VueRouter({
    routes: [
        {path: '/search/:words?', component: VSearch}
    ]
})
```

![|450](../../../../../_attachments/Pasted%20image%2020250525210648-20260209001318-2x1l8he.png)

就算没有传递参数, 页面的基本框架也已经顺利展示.
