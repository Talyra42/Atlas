### 解决 this 指向的问题

准确说, 是组件实例的 state 属性. 只有类定义的组件, 才有 state 属性, 所以我们后面就不再研究函数式组件了.

> 注意, 后面的 hooks 也可以, 同时也是函数式组件, 不过这里先不研究.

我们尝试做一个效果: 屏幕上面显示一句话, 通过点击可以来回进行切换.

![image](../../../../../_attachments/image-20250512075412-wdl7knf.png)

经过思考, 其实就是两种状态, 所以这是一个布尔类型的值, 我们不妨想办法给 state 里面, 放一个 isHot 的布尔值. 这里因为需要初始化, 所以需要写一个构造器!

这里的构造器需要传入什么呢? 这就需要查阅[官方文档](https://zh-hans.react.dev/reference/react/Component#constructor)了.

![image](../../../../../_attachments/image-20250512075731-hd6434m.png)

这里的 props 是后面的东西, 这里是必要的, 所以直接写上就好.

随后, 我希望给 state 里面加东西, 这个 state 是一个**对象类型**, 所以不能直接设置为一个布尔值.

```html
<script type="text/babel">
    // 创建类式组件
    class Weather extends React.Component {
        constructor(props) {
            super(props);
            this.state = {
                isHot: true,
            }
        }
        render() {
            return <h2>今天天气很炎热</h2>
        }
    }
    // 渲染组件到页面
    ReactDOM.render(<Weather/>, document.getElementById("test"))
</script>
```

现在, 我们需要读取这个值. 这个值在组件的实例对象身上, 所以直接使用 this 就能获取. 下面返回, 三元表达式即可:

```javascript
render() {
    return <h2>今天天气很{this.state.isHot ? "炎热" : "寒冷"}</h2>
}
```

> 同时, 可以在开发者工具中看到这个组件上面的所有状态信息
>
> ![image](../../../../../_attachments/image-20250512080302-p49dscu.png)

接下来, 想办法实现点击后修改吧! 在 React 中, 之前的三种写法都是可以正常使用的, 不过还是更为推荐直接在标签中书写. 就是类似于 `<button onclick="xxx"></button>` 这种.

这里需要注意, React 中所有 on 开头的事件全部都被重写, 变成了 onClick, 小驼峰的写法. 同时需要注意, 传入的函数不能有小括号, 原生 JS 中, 点击的意思是点击后, 执行字符串中的代码; React 中, 则是返回值的形式. 目前可以写代码:

```html
<script type="text/babel">
    // 创建类式组件
    class Weather extends React.Component {
        constructor(props) {
            super(props);
            this.state = {
                isHot: true,
            }
        }

        render() {
            return <h2 onClick={changeWeather}>今天天气很{this.state.isHot ? "炎热" : "寒冷"}</h2>
        }
    }

    // 渲染组件到页面
    ReactDOM.render(<Weather/>, document.getElementById("test"))

    function changeWeather() {
        console.log("改变天气");
    }
</script>
```

现在我们准备修改了, 可以先试试能不能读取到这个属性:

![image](../../../../../_attachments/image-20250512081349-vf5megg.png)

看起来是不可以的. 这里是因为外部的函数, 无法访问到组件的 this. 只把函数写在类里面是不够的, 还需要有 this 的指向.

```html
<script type="text/babel">
    // 创建类式组件
    class Weather extends React.Component {
        constructor(props) {
            super(props);
            this.state = {
                isHot: true,
            }
        }

        changeWeather() {
            // 放在了类的原型对象上 提供实例使用
            console.log(`Weather -> ${this.state.isHot}`)
        }

        render() {
            return <h2 onClick={this.changeWeather}>今天天气很{this.state.isHot ? "炎热" : "寒冷"}</h2>
        }
    }

    // 渲染组件到页面
    ReactDOM.render(<Weather/>, document.getElementById("test"))
</script>
```

这里的 changeWeather 中, this 其实还是指向 undefined. 这是因为类并不是通过实例调用的. 这里我们简单复习一下类中方法的 this 指向.

```html
<script type="text/javascript">
    class Person {
        constructor(name, age) {
            this.name = name;
            this.age = age;
        }
        speak(){
            console.log(this)
        }
    }

    const p1 = new Person('yyt', 18);
    p1.speak(); // 通过实例调用speak方法

    const x = p1.speak;
    x(); // undefined 这是直接调用, 找不到this的.
    /*
    类的局部方法 默认开启了局部的严格模式!
    所以这个时候的this就是undefined了.
     */
</script>
```

那么回到刚才的代码中, 其实问题就是, `this.changeWeather`, 本质上就是顺着原型链, 找到了 changeWeather 这个东西, 并且进行回调, 并没有正确的进行调用, 而是一个直接调用.

那么如何解决的? 其实只要一行代码就解决了. 在构造方法中, 我们给这个函数绑定一下 this 就好:

```javascript
this.changeWeather = this.changeWeather.bind(this)
```

`.bind` 方法会返回一个新的函数, 这个新函数是改好 this 的一个新的函数. 至此, 我们就成功解决了 this 的指向问题.

### 解决切换的问题 setState

我们如果直接切换原来的值, 会发现就算成功修改了, 前端显示也是没有任何变化的.

```html
<script type="text/babel">
    // 创建类式组件
    class Weather extends React.Component {
        constructor(props) {
            super(props);
            this.state = {
                isHot: true,
            }
            this.changeWeather = this.changeWeather.bind(this)
        }

        changeWeather() {
            // 放在了类的原型对象上 提供实例使用
            console.log(`Weather -> ${this.state.isHot}`)
            this.state.isHot = !this.state.isHot;
        }

        render() {
            return <h2 onClick={this.changeWeather}>今天天气很{this.state.isHot ? "炎热" : "寒冷"}</h2>
        }
    }

    // 渲染组件到页面
    ReactDOM.render(<Weather/>, document.getElementById("test"))
</script>
```

![image](../../../../../_attachments/image-20250512083427-zzij1mg.png)

通过输出, 我们发现变量的数据已经进行了切换. 但是回顾一下, <span data-type="text" style="background-color: var(--b3-card-error-background); color: var(--b3-card-error-color);">状态的数据我们是不能直接进行更改的</span>! 进入开发者控制台, 可以看到其实压根没有变化.

这里我们需要借助一个内部的 API 来进行更改: `setState()` 可以直接进行调用. (通过查看原型链就知道了)

```javascript
changeWeather() {
    // 放在了类的原型对象上 提供实例使用
    console.log(`Weather -> ${this.state.isHot}`)
    // 这是错误的写法
    // this.state.isHot = !this.state.isHot;
    this.setState({isHot: !this.state.isHot});
}
```

至此, 已经成功进行修改!

![image](../../../../../_attachments/image-20250512084158-cwotg31.png)![image](../../../../../_attachments/image-20250512084207-up6ogv4.png)

这里的函数传入的是一个对象, 里面设置需要更改的值为更改后的值即可.

> 注意
>
> setState 方法是一个合并的动作, 仅仅会更新传入的需要修改的值, 原来的其他值都是存在的!
>
> 另外, 构造器只会调用一次, 而 render 会调用 1+n 次. 1 是一开始显示到页面上, n 是状态更新的次数.

### state 的简写方式

上面的代码还是过于复杂, 不适合写入大型项目当中. 类里面的方法, 其实大部分都是回调事件, 如果有很多的点击事件, 则要写一堆的 `bind` 方法, 这并不是我们想要的结果. 最后我们可以写出如下代码:

```html
<script type="text/babel">
    class Weather extends React.Component {
        // 给类追加属性 可以直接赋值 进而初始化 不需要写在构造器中
        state = {isHot: true};

        // 自定义方法
        // 使用箭头函数 默认没有自己的this, 会自动寻找外层的this 作为自己的this!
        // 这样就不需要绑定各种东西了
        changeWeather = () => {
            this.setState({isHot: !this.state.isHot});
        }

        render() {
            return <h2 onClick={this.changeWeather}>今天天气很{this.state.isHot ? "炎热" : "寒冷"}</h2>
        }
    }

    ReactDOM.render(<Weather/>, document.getElementById("test"))
</script>
```

这里我们可以总结一些规律:

1. 给类初始化 state, 不需要在构造器中写
2. 自定义方法, 统一写在类内, 并且使用**函数名 = 箭头函数**的形式.
3. 构造器并不是必要的

虽然刚才的写法非常标准, 但是还是比较麻烦, 不方便.

### state 总结

1. state 已经是最复杂的一个部分了, 只要这个部分学习的没有问题, 后面学起来就会非常轻松了!
2. state 是一个对象, 储存了各种变量的状态, 通过 setState 方法, 可以设置 state 里面的属性, 同时更新页面的显示.
3. 自定义方法, 一定用箭头函数的形式, 不然会造成 this 指向出错.
