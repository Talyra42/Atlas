我们在 router 5 中都知道, Navlink 在点击的时候, 可以自动添加一个 active 属性, 进而实现高亮效果. 但是如果默认的高亮效果不是 active, 则无法正常触发效果.

在版本 5 的时候, 我们可以直接使用 `activeClassName` 来选择我们想要的效果, 但是这里就不可以了, 会直接报错. 我们必须要将 className 的值转换为一个函数, 进而设置自定义样式.

并且这个函数是存在一个参数的! 默认传入的对象为一个参数, 我们根据这个参数来判断是否点击就好, 这个参数中存在一个 isActive 的布尔值代表是否点击, 可以参考下面的代码:

```jsx
<NavLink className={
    // 注意 这里使用了解构赋值
    ({isActive}) => {
        return (isActive ? "list-group-item active" : "list-group-item")
    }
} to={'/home'}>Home</NavLink>
<NavLink className={
    ({isActive}) => {
        return (isActive ? "list-group-item active" : "list-group-item")
    }
} to={'/about'}>About</NavLink>
```

这样子非常的麻烦, 但是自定义确实高了不少. 为了方便, 我们可以将其中的内容抽象为方法:

```jsx
// 定义一个方法 用来判断样式
const computedClassName = ({isActive}) => {
    return (isActive ? "list-group-item active" : "list-group-item")
}
```
