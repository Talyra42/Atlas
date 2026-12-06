### props 基本使用

我希望, 一个组件就是一个人, 这个人是一个列表, 多级结构. 可以写出如下代码:

```html
<script type="text/babel">
    class Person extends React.Component {
        state = {
            name: "yyt",
            gender: "女",
            age: 18
        }

        render() {
            return (
                <ul>
                    <li>姓名: {this.state.name}</li>
                    <li>性别: {this.state.gender}</li>
                    <li>年龄: {this.state.age}</li>
                </ul>
            );
        }
    }

    ReactDOM.render(<Person/>, document.getElementById("test"))
</script>
```

![image](../../../../../_attachments/image-20250512090735-iqcjrko.png)

这里的信息都是写死的, 我希望我能够从外部传入一些信息, 作为组件的属性, 比如我要渲染多个标签:

```javascript
ReactDOM.render(<Person/>, document.getElementById("test"))
ReactDOM.render(<Person2/>, document.getElementById("test2"))
```

如果每个单独的人都是一个独立的组件, 会非常麻烦, 甚至不太可能. 所以, 我们需要给组件进行传参即可.

作为 html 标签, 组件也是可以写的, 假如我传递一个 name 为 yyt:

```js
ReactDOM.render(<Person name="yyt"/>, document.getElementById("test"))
```

![image](../../../../../_attachments/image-20250512091214-4fxkk5i.png)

至此, name 已经成功通过 props 进行传递了! 传入剩下的内容, 并且通过 `this.props` 进行访问即可:

```html
<div id="test"></div>
<div id="test2"></div>

<script type="text/babel">
    class Person extends React.Component {

        render() {
            return (
                <ul>
                    <li>姓名: {this.props.name}</li>
                    <li>性别: {this.props.gender}</li>
                    <li>年龄: {this.props.age}</li>
                </ul>
            );
        }
    }

    ReactDOM.render(<Person name="yyt" age="18" gender="女"/>, document.getElementById("test"))
    ReactDOM.render(<Person name="lc" age="19" gender="男"/>, document.getElementById("test2"))
</script>
```

![image](../../../../../_attachments/image-20250512091500-l8osfwx.png)

### 批量传递 props

假如有很多的人, 或者人的信息是服务器传入的, 则肯定不是一个一个写的.

可以使用语法糖: `...p`​ 来传递, 假设有对象 p, 属性名称一一对应, 则可以正常使用, 这就是展开运算. 当然, 这是 js 代码, 需要用 `{}` 括起来. 另外, 这种写法是 babel 独有的, 且只能用于标签传递, 别的地方不能这么干.

```js
const persons = [
    {name: "yyt", age: 18, gender: '女'},
    {name: "lc", age: 19, gender: '男'}
]
ReactDOM.render(<Person {...persons[0]}/>, document.getElementById("test"))
ReactDOM.render(<Person {...persons[1]}/>, document.getElementById("test2"))
```

![image](../../../../../_attachments/image-20250512092446-e70jlx2.png)

### 对 props 进行限制

假如说, 我希望所有人的 age 都 +1, 但是可能传入的 age 为: `"18"`​ , 一个字符串, 这个时候我如果要 +1, 则会出现显示年龄为 `"181"`  的情况, 这不是我们所期望的.

又或者说, 现在性别没有传入的话, 我希望能提供一个默认值, 男或者女. 再或者说, 现在名字都没有传入, 直接报错, 也就是必须传入.

根据需求, 就可以设置 Types 了. 既然说了 types, 自然就是一个新的 js 库了: 直接引入即可:

```html
<script src="https://lf3-cdn-tos.bytecdntp.com/cdn/expire-1-M/prop-types/15.8.1/prop-types.min.js" type="application/javascript"></script>
```

引入后, 就可以对组件的标签属性进行限制了. 一旦引入, 全局就多了一个新的对象: `PropTypes`, 方便进行限制.

同理, 默认值的设置也是类似的, 给对象添加一个 defaultProps 即可.

```html
<script type="text/babel">
    class Person extends React.Component {

        render() {
            // 通过解构赋值 获取三个属性
            const {name, age, gender} = this.props;
            return (
                <ul>
                    <li>姓名: {name}</li>
                    <li>性别: {gender}</li>
                    <li>年龄: {age + 1}</li>
                </ul>
            );
        }
    }

    // 添加标签属性的类型规则
    Person.propTypes = {
        name: PropTypes.string.isRequired,
        gender: PropTypes.string
    }

    // 设置标签属性的默认值
    Person.defaultProps = {
        gender: "不知道~",
        age: 18
    }

    ReactDOM.render(<Person age={18}/>, document.getElementById("test"))
    ReactDOM.render(<Person name="yyt" gender="女"/>, document.getElementById("test2"))
</script>
```

特殊一些的, 如果我限制传入的只能是方法, 则不是 `PropTypes.function`​, 而是 `PropTypes.func`, 避免冲突.

### props 的简写方式

> 这里先注意一下, props 是只读的, 不允许修改! 如果修改就一定会报错

给类自身加东西, 我们不一定要写在类的外面的, 还可以直接写在类的里面, 直接写在类的里面就行, 这样子类的优越性就出现了: 所有和类相关的东西, 仅仅写在类的里面.

```html
<script type="text/babel">
    class Person extends React.Component {
        render() {
            // 通过解构赋值 获取三个属性
            const {name, age, gender} = this.props;
            return (
                <ul>
                    <li>姓名: {name}</li>
                    <li>性别: {gender}</li>
                    <li>年龄: {age + 1}</li>
                </ul>
            );
        }

        // 设置标签类型
        static propTypes = {
            name: PropTypes.string.isRequired,
            gender: PropTypes.string
        }

        // 设置标签默认值
        static defaultProps = {
            gender: "不知道~",
            age: 18
        }
    }

    ReactDOM.render(<Person age={18} name={"lc"}/>, document.getElementById("test"))
    ReactDOM.render(<Person name="yyt" gender="女"/>, document.getElementById("test2"))
</script>
```

### 类式组件的构造器与 props

我们都知道, 类式组件是可以写构造器的, 其中会传入一个 props 参数. 更改上面的代码, 可以发现输出后的 props 内容如下:

```html
<script type="text/babel">
    class Person extends React.Component {
        constructor(props) {
            console.log(props);
            super(props);
        }

        render() {
            // 通过解构赋值 获取三个属性
            const {name, age, gender} = this.props;
            return (
                <ul>
                    <li>姓名: {name}</li>
                    <li>性别: {gender}</li>
                    <li>年龄: {age + 1}</li>
                </ul>
            );
        }

        // 设置标签类型
        static propTypes = {
            name: PropTypes.string.isRequired,
            gender: PropTypes.string
        }

        // 设置标签默认值
        static defaultProps = {
            gender: "不知道~",
            age: 18
        }
    }

    ReactDOM.render(<Person name={"yyt"} gender="女"/>, document.getElementById("test"))
</script>
```

这里的控制台输出如下:

![image](../../../../../_attachments/image-20250512153104-h03h4xk.png)

虽然年龄参数没有进行传递, 它也存在一个默认值.

这里就算不传给 super 函数, 运行起来也是没有任何问题的. 所以为什么需要写构造器呢?

构造函数仅仅有两种用法:

1. 通过给状态初始化
2. 给事件处理器绑定实例, 比如 `bind(this)`.

无论如何, 构造器<span data-type="text" style="background-color: var(--b3-card-error-background); color: var(--b3-card-error-color);">只要写了, 必须要调用 super</span>, 否则可能造成无法确认的错误.

> 总结就是: 构造器是否接收 props, 是否传递给 super, 取决于是否希望在构造器中通过 this 获取 props. (几乎用不到的)

### 函数式组件使用 props

对于函数式组件, 虽然没有 state, 但是是可以使用 props 的, 因为函数可以接收参数的.

对于函数来说, 会自动传入一个 props 对象, 通过解构赋值即可获取其中的内容.

```html
<script type="text/babel">
    // 函数式组件
    function Person2 (props) {
        console.log(props);
        // 解构赋值
        const {name, age, gender} = props;
        return (
            <ul>
                <li>姓名: {name}</li>
                <li>年龄: {age}</li>
                <li>性别: {gender}</li>
            </ul>
        );
    }

    ReactDOM.render(<Person2 name={"yyt"} gender="女" age={18}/>, document.getElementById("test"))
</script>
```

如果需要加上约束条件, 使用的时候是一样的, 是什么组件, 就给这个组件添加属性即可:

```javascript
Person2.propTypes = {
    name: PropTypes.string.isRequired,
}
```

### 总结 props

props 就是标签的属性, 传入的是 key-value 的形式, 获取的时候也是 key-value.

如果需要限制, 假如两个属性即可, 不过需要引入对应的库.

函数式组件也可以使用 props, 不过其他的就用不了了.
