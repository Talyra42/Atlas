## 骨架的意义

我们已经跑通了一个应用，但是那是照抄。

骨架的意义在于，我们写的每一个 Textual 应用基本都长这个样子，理解他就理解了整个框架的运转方式。

一个基本的骨架由三个动作组成：

```python
from textual.app import App, ComposeResult
from textual.widgets import Static


class HelloApp(App):  # 继承 App
    def compose(self) -> ComposeResult:  # 声明界面
        yield Static("Hello!")


if __name__ == "__main__":
    HelloApp().run()  # 启动
```

## App 类的角色

App 是整个应用的根和总控，继承它，就可以直接获得一整套的基础设施：事件循环、终端接管与还原、键盘鼠标输入处理、渲染调度、退出机制。我们不需要自己写一套监听键盘之类的底层代码。

另外，也可以在类上挂一些应用级的配置，作为类的属性，比如：

```py
from textual.app import App, ComposeResult
from textual.widgets import Static, Header


class HelloApp(App):
    # 顶部 Header 显示的标题
    TITLE = "My Application"
    # 副标题
    SUB_TITLE = "第一个 Demo"
    # 按键绑定
    BINDINGS = [("q", "quit", "退出")]

    def compose(self) -> ComposeResult:
        yield Header()
        yield Static("Hello!")


if __name__ == "__main__":
    HelloApp().run()
```

然后启动，就可以看到这些属性了：

![image](../../../../../_attachments/image-20260619115144-x6pez0d.png)

这里可以记住：用大写类属性来声明应用的静态配置。这是一种声明式风格，我们描述应用是什么样子，而不是通过命令去配置它。

## compose 与 yield

这是本讲的核心，为什么 compose 用的是 yield 而不是 return？

先要看它解决什么问题。compose 的职责是回答：这个应用界面应该由哪些组件构成。

如果用 return，一次只能返回一个东西，如果需要返回多个东西，则需要手动打包成一个列表。而 yield 让这个函数变成一个生成器，它可以一个一个交付组件，写起来更加自然，还可以中间插入逻辑。

```py
def compose(self) -> ComposeResult:
    yield Header()
    # 可以在生成组件的过程中夹杂普通 Python 逻辑
    for name in ["首页", "设置", "关于"]:
        yield Static(name)  # 循环里逐个产出，return 做不到这么顺
    if self.show_footer:
        yield Footer()  # 条件产出
```

更深一层的原理：compose 产出的这些组件，会被 Textual 组织成一棵组件树，也就是 DOM。这个东西的原理和网页的 DOM 是一个概念，App 是树根，compose 里 yield 出的组件是它的子节点；如果某个组件内部又有自己的 compose，就形成更深的层级。

```txt
App (根)
├── Header
├── Static("内容区")
└── Footer
```

另外需要知道，compose 只负责声明初始结构，它只会在应用启动时执行一次，而不是每次都跑的渲染函数。界面后续的变化，靠的是响应式属性和动态增删组件，不是反复调用 compose。

## 组件嵌套

实际应用里组件不会是平铺的，而是用容器把他们包装起来，成为层级，通过 `with` 语法：

```python
from textual.app import App, ComposeResult
from textual.widgets import Static, Header, Footer, Button
from textual.containers import Vertical, Horizontal


class HelloApp(App):
    def compose(self) -> ComposeResult:
        yield Header()
        with Horizontal():
            yield Button("左")
            with Vertical():
                yield Static("右上")
                yield Static("右下")
        yield Footer()


if __name__ == "__main__":
    HelloApp().run()
```

这样就实现了基础的布局了：

![image](../../../../../_attachments/image-20260619121804-xddodzl.png)

对应的组件树为：

```txt
App
├── Header
├── Horizontal
│   ├── Button("左")
│   └── Vertical
│       ├── Static("右上")
│       └── Static("右下")
└── Footer
```

## 生命周期方法

App 有几个特定时机会被自动调用的方法，叫做生命周期钩子。最常用的是 `on_mount`：

```py
class HelloApp(App):
    def compose(self) -> ComposeResult:
        yield Static("内容", id="box")

    def on_mount(self) -> None:
        # compose 之后、界面就绪时调用，适合做"初始化设置"
        self.query_one("#box").styles.background = "blue"
```

对比一下 compose：

||compose|on_mount|
| ---------------------| ----------------------| --------------------------|
|调用时机|应用启动、构建组件树时|组件树构建完成、已挂载后|
|职责|声明界面由哪些组件组成|对已存在的组件做初始化操作|
|能否操作组件|不能|能|
|用 yield 还是普通代码|yield 出组件|普通代码，不 yield|

## run 与退出

`run()` 是启动入口，它会阻塞：接管终端、进入事件循环，直到应用退出才返回。

退出用 `self.exit()`​，而且它有个很实用的特性：可以带一个返回值，这个值会成为 `run()` ​的返回结果。

```py
from textual.app import App, ComposeResult
from textual.widgets import Button


class AskApp(App):
    def compose(self) -> ComposeResult:
        yield Button("同意", id="yes")
        yield Button("拒绝", id="no")

    def on_button_pressed(self, event: Button.Pressed):
        self.exit(event.button.id)


if __name__ == "__main__":
    result = AskApp().run()
    print(f"用户选择了：{result}")
```

执行效果如下：

![Peek 2026-06-19 12-26](../../../../../_attachments/Peek%202026-06-19%2012-26-20260619122700-0ahcxwv.gif)

可以看到，Textual 应用可以像一个函数一样被调用：启动它、让用户交互、拿到一个结果、继续我们的其他程序。

它可以干净的嵌入到更大的脚本里面，而不是一个孤立的程序；同时，我们也可以声明返回的类型，只需要写 `class AskApp(App[str])`，就可以设置类型为字符串。
