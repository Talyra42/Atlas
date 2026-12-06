## 为什么不直接用 on_key

前面一开始的时候，我们已经可以通过 `on_key` 接住用户的按键了，但是为什么我们的快捷键不直接在这里进行绑定呢？

其实能用，只是会存在一些硬伤：

- 命令式，啰嗦
- 用户不知道有哪些快捷键
- 难以维护

Textual 的解决方法是声明化：用一张表来声明哪个键对应哪个动作、动作叫做什么名字、给用户看的说明是什么。框架负责把按键路由到对应的动作，还自动的显示在 Footer 上。

这就是 BINDINGS + Actions 系统。

## BINDINGS 表

快捷键的声明其实就是这样的一张表：

```py
from textual.app import App, ComposeResult
from textual.widgets import Footer, Label


class MyApp(App):
    BINDINGS = [
        ("q", "quit", "退出"),
        ("n", "new_item", "新建"),
        ("d", "delete_item", "删除"),
    ]

    def compose(self) -> ComposeResult:
        yield Label("q 退出，n 新建，d 删除")
        yield Footer()


if __name__ == "__main__":
    MyApp().run()
```

跑起来就可以看到 Footer 上面的提示了：

![image](../../../../../_attachments/image-20260619185121-gapvw46.png)

这里三元组的含义为： **（触发的键，要执行的动作名，展示给用户的描述）** 。

Footer 会自动读取 BINDINGS，把每个快捷键和它的说明展示出来：用户不需要看文档，就知道这些键的作用了；这直接解决了用户不清楚功能的问题。

## Action 方法

上面 BINDINGS 里面的第二个动作名，对应了一个命名约定的方法：`action_<动作名>`。

```py
from textual.app import App, ComposeResult
from textual.widgets import Footer, Label


class MyApp(App):
    BINDINGS = [
        ("q", "quit", "退出"),
        ("n", "new_item", "新建"),
        ("d", "delete_item", "删除"),
    ]

    def compose(self) -> ComposeResult:
        yield Label("q 退出，n 新建，d 删除")
        yield Footer()

    def action_new_item(self):
        self.notify("新建了一项")

    def action_delete_item(self):
        self.notify("删除了一项")


if __name__ == "__main__":
    MyApp().run()
```

对于 `exit` 来说，不需要我们手动写，它直接内置了。

这样，BINDINGS 就专门管理按键映射到哪个动作，而 Action 用来管理动作具体干什么事情。

## 动作不止来自按键

action 是一套通用的命名动作系统，按键只是触发它的方式之一。同一个 action 可以被多种入口调用：

```py
class MyApp(App):
    BINDINGS = [("n", "new_item", "新建")]

    def action_new_item(self) -> None:
        self.notify("新建")

    def on_button_pressed(self, event: Button.Pressed) -> None:
        # 按钮也能触发同一个 action，无需重复写逻辑
        self.run_action("new_item")
```

同时，动作也可以携带参数，类似于函数调用的字符串语法：

```py
BINDINGS = [
    ("r", "set_color('red')", "变红"),  # 动作名带参数
    ("g", "set_color('green')", "变绿"),
]

def action_set_color(self, color: str) -> None:  # 参数自动传进来
    self.screen.styles.background = color
```

甚至可以做成链接之类的样式；这就是为什么强烈不建议把逻辑直接写死在 on_key 里面了。

## 绑定的作用域与优先级

BINDINGS 不仅仅能写在 App 上，任何组件都能有自己的 BINDINGS，这就有了一个机制：按键的处理和焦点相关，遵循从聚焦的组件向上的顺序。

当我们按下一个键，Textual 会先看当前焦点的组件有没有绑定这个键，如果没有则向上寻找，最后到达 App。这个和前面说的冒泡是同一个方向。

```py
class SearchBox(Input):
    BINDINGS = [("escape", "clear", "清空")]  # 只在这个输入框聚焦时，esc 才清空

    def action_clear(self) -> None:
        self.value = ""
```

这样的意义在于：不同组件可以复用同一个按键做不同的事情，取决于焦点在谁的身上。比如列表聚焦时按 enter 是打开，输入框聚焦时是提交，互不干扰。

另外，还可以设置优先级。`priority=True` 的绑定会优先于普通绑定被检查，常用于全局快捷键。

## 绑定的进阶写法

几个使用细节：

```py
from textual.binding import Binding

BINDINGS = [
    # 1. 一个键可写多个组合，逗号分隔
    ("q,escape", "quit", "退出"),

    # 2. 组合键
    ("ctrl+s", "save", "保存"),

    # 3. 用 Binding 对象做更精细控制
    Binding("d", "delete", "删除", show=False),      # show=False：不在 Footer 显示
    Binding("f5", "refresh", "刷新", priority=True), # 优先级绑定
]
```

Binding 对象相比普通的三元组，多了 show、priority 等选项。常用的键名直接写就可以了，组合键用 `ctrl+` ​这种组合。

## 与命令面板的关系

Textual 自带的命令面板，像 VSCode 一样弹出一个可以搜索的命令列表。它和 action 系统是配套的，我们定义的动作可以暴露到命令面板，让用户搜索执行。这给了快捷键之外的第二种发现和触发动作的方式。
