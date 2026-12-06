React 中的 ref 可以获取到真实的 DOM！

### 字符串形式的 ref

假如我希望实现一个效果, 左边一个输入框, 点击按钮后, 弹出输入的内容; 右边的输入框, 失去焦点后, 弹出输入的内容.

先搭建好框架:

```html
<script type="text/babel">
    class Demo extends React.Component {
        showData = () => {
            // 展示左侧输入框的数据
            console.log(this);
        }
        render() {
            return (
                <div>
                    <input type="text" placeholder="点击按钮提示数据"/>
                    <button onClick={this.showData}>点我提示数据</button>
                    <input type="text" placeholder="失去焦点提示数据"/>
                </div>
            );
        }
    }
    ReactDOM.render(<Demo/>, document.getElementById("app"));
</script>
```

这里, 我们想要获取到这个 input, 不需要写 document...之类的东西了, 可以使用 `ref` 对单独的内容进行标识. 只要标识了 input 框, 就可以看到, 对应的组件已经放入了类对象的 refs 中:

```javascript
render() {
    return (
        <div>
            <input ref="input1" type="text" placeholder="点击按钮提示数据"/>
            <button onClick={this.showData}>点我提示数据</button>
            <input type="text" placeholder="失去焦点提示数据"/>
        </div>
    );
}
```

![image](../../../../../_attachments/image-20250512160108-v01khy9.png)

注意, 这里获取的不是虚拟 DOM, 而是真实的 DOM, 所以该有的东西都有, 都可以进行获取, 甚至是修改.

这样, 就可以非常方便的获取到输入框中的内容了.

```html
<script type="text/babel">
    class Demo extends React.Component {
        showData = () => {
            // 通过结构 获取input输入框
            const {input1} = this.refs;
            alert(input1.value);
        }

        render() {
            return (
                <div>
                    <input ref="input1" type="text" placeholder="点击按钮提示数据"/>
                    <button onClick={this.showData}>点我提示数据</button>
                    <input type="text" placeholder="失去焦点提示数据"/>
                </div>
            );
        }
    }

    ReactDOM.render(<Demo/>, document.getElementById("app"));
</script>
```

![image](../../../../../_attachments/image-20250512160421-i6sbs6c.png)

第二个输入框, 我们的需求是失去焦点, 根据之前的写法, `onblur`​, 这里推断为 `onBlur`, 直接写, 至此完成案例.

```javascript
class Demo {
	showData2 = () => {
	    const {input2} = this.refs;
	    alert(input2.value);
	}

	render() {
    	// 失去焦点 对应的就是onBlur了
    	return (
    	    <div>
    	       <input ref="input1" type="text" placeholder="点击按钮提示数据"/>
    	       <button onClick={this.showData}>点我提示数据</button>
    	       <input onBlur={this.showData2} ref="input2" type="text" placeholder="失去焦点提示数据"/>
    	    </div>
    	);
	}
}
```

![image](../../../../../_attachments/image-20250512160642-pug79kg.png)

综上, 其实 ref 就是原来的 ID 的改版, 让我们更加方便的获取到元素.

### 回调形式的 ref

其实字符串类型的 ref 是即将过时的内容, 因为它本质还是操作了真实的 DOM, 这可能导致一些未知的错误.

回调 ref, 顾名思义就是 ref 变成了一个回调函数. 我们不妨写一个回调函数输出传入的参数看看:

```html
<script type="text/babel">
    class Demo extends React.Component {
        render() {
            // 失去焦点 对应的就是onBlur了
            return (
                <div>
                    <input ref={(s) => {
                        console.log(`Hello`, s);
                    }} type="text" placeholder="点击按钮提示数据"/>
                    <button onClick={this.showData}>点我提示数据</button>
                </div>
            );
        }
    }

    ReactDOM.render(<Demo/>, document.getElementById("app"));
</script>
```

![image](../../../../../_attachments/image-20250512162023-nsd22p7.png)

可以看到, 默认传入的其实就是真实 DOM. 我们为了方便, 通常在这里将传入的组件挂载到实例对象上. 参考代码如下:

```html
<script type="text/babel">
    class Demo extends React.Component {
        showData = () => {
			// input 也是可以解构赋值的
			const {input1} = this;
            // 直接从自身获取即可
            alert(input1.value);
        }

        render() {
            // 失去焦点 对应的就是onBlur了
            return (
                <div>
                    <input ref={(s) => {
                        this.input1 = s;
                    }} type="text" placeholder="点击按钮提示数据"/>
                    <button onClick={this.showData}>点我提示数据</button>
                </div>
            );
        }
    }

    ReactDOM.render(<Demo/>, document.getElementById("app"));
</script>
```

![image](../../../../../_attachments/image-20250512162256-kdbgsem.png)

这样可以避免一些效率上的问题.

> 注意, ref 等于一个回调函数, react 会自动调用这个函数, 我们是不需要手动调用的.

#### ref 回调函数调用次数问题

可以阅读官网: 在更新这个组件的过程中, 其实 ref 中的内联函数会被调用两次的. 第一次传入的参数是 null, 第二次传入的参数才是 DOM 元素. 这是因为渲染的时候会出现一个新的函数实例, React 会清空原来的 ref 并且设置新的.

> 无论如何, 一般来说这是无关竟要的.

点击切换按钮, 导致页面重绘, 可以发现如下输出内容:

```html
<script type="text/babel">
    class Demo extends React.Component {
        state = {isHot: false};

        changeWeather = () => {
            const {isHot} = this.state;
            this.setState({isHot: !isHot});
        }

        render() {
            const {isHot} = this.state;
            return (
                <div>
                    <h2>今天天气很 {isHot ? "炎热" : "寒冷"}</h2>
                    <input ref={(currentNode) => {
                        this.input1 = currentNode;
                        console.log("@", currentNode);
                    }} type="text"/>
                    <button onClick={() => {
                        alert(this.input1.value);
                    }}>点我提示数据
                    </button>
                    <button onClick={this.changeWeather}>点我切换添加</button>
                </div>
            );
        }
    }

    ReactDOM.render(<Demo/>, document.getElementById("app"));
</script>
```

![image](../../../../../_attachments/image-20250512163711-wz04chq.png)

这里的 null 就是第一次渲染的时候传入的内容了. 不过, 原功能其实不会受到任何影响.

如果需要避免, 将内联函数转换为 class 的绑定函数即可只输出一次了.

```html
<script type="text/babel">
    class Demo extends React.Component {
        state = {isHot: false};

        changeWeather = () => {
            const {isHot} = this.state;
            this.setState({isHot: !isHot});
        }

        saveInput = (currentNode) => {
            this.input1 = currentNode;
            console.log("@", currentNode);
        }

        render() {
            const {isHot} = this.state;
            return (
                <div>
                    <h2>今天天气很 {isHot ? "炎热" : "寒冷"}</h2>
                    <input ref={this.saveInput} type="text"/>
                    <button onClick={() => {
                        alert(this.input1.value);
                    }}>点我提示数据
                    </button>
                    <button onClick={this.changeWeather}>点我切换添加</button>
                </div>
            );
        }
    }

    ReactDOM.render(<Demo/>, document.getElementById("app"));
</script>
```

运行后, 就算多次切换, 也没有任何的问题, 仅仅会输出一次.

![image](../../../../../_attachments/image-20250512164313-8askz3w.png)

### createRef API

这是一个最新的 API, 如下代码运行, 控制台将会输出:

```html
<script type="text/babel">
    class Demo extends React.Component {
        /*
        调用后 返回一个容器, 这个容器可以储存被ref标识的节点
         */
        myRef = React.createRef()

        render() {
            return (
                <div>
                    {/*这里, 发现你传入的是一个容器, 则会全自动的将该容器存入对应的容器当中*/}
                    <input ref={this.myRef} type="text"/>
                    <button onClick={() => {
                        { /*输出看看容器是怎么存储的*/ }
                        console.log(this.myRef);
                    }}>点我提示数据
                    </button>
                </div>
            );
        }
    }

    ReactDOM.render(<Demo/>, document.getElementById("app"));
</script>
```

![image](../../../../../_attachments/image-20250512164818-k9o3r5f.png)

可以看到, 我们可以使用 current 来获取这个真实 DOM, 随后获取对应的 value 了.

```javascript
console.log(this.myRef.current.value);
```

不过这里需要注意, 这个容器只能储存一个真实 DOM, 不能够储存一堆的 DOM 进来. 所以繁琐的就是会创建许多的容器, 不过确实是目前 React 最为推荐的形式.

### 总结 ref

不推荐字符串类型的 ref, 推荐回调内联类型或者使用 API. 使用的时候, 根据想法使用即可.

> 实话说, 内联函数用的是最多的, 即便刷新可能出现问题, 但是这种问题是少之又少的, 可以忽略.

### 事件处理

其实, React 中的事件处理拥有一般规律:

1. 通过 onXXX 来指定事件处理的函数, 一定注意大小写.
2. 这是因为 React 中使用的是自定义的合成事件, 而不是原生的 DOM 事件.
3. 同时, React 中的事件是通过事件委托的形式处理的
4. 通过 event.target 得到发生事件的 DOM 元素对象.

不过, 这里结合前面的 ref, 提示: **不要过度依赖 ref! 推荐使用 evenv.target 来获取 DOM 元素对象**
