## 状态与界面同步的难题

之前我们可以展示数据，但是如果我们多个界面都要展示这个数据呢？那么其实就容易出现一致性问题。

之前我们实现一个计数器，需要直接修改对应的文本内容：

```py
def tick(self):
    self.elapsed += 1
    self.query_one("#digits").update(str(self.elapsed))       # 改第1处
    self.query_one("#bar").progress = self.elapsed            # 改第2处
    self.query_one("#status").update(f"已用 {self.elapsed}s")  # 改第3处
```

每增加一个显示位置，那么就需要多写一行同步，这是非常不健康的。

Textual 的哲学是：减少手动更新组件的画面，Textual 倾向于通过响应式属性自动完成。reactive 就是用来做这个事情的：我们只需要改数据，界面就会自动跟着变。

## reactive 是什么

理解为 Vue 的 reactive 就可以了，这里不多说了，直接看怎么用：

```py
from textual.app import App, ComposeResult
from textual.widgets import Button, Label
from textual.reactive import reactive
from textual import on


class MyApp(App):
    # 定义响应式属性
    counter = reactive(0, recompose=True)

    def compose(self) -> ComposeResult:
        yield Label(f"Counter is {self.counter}")
        yield Button("+", id="inc")
        yield Button("-", id="dec")

    @on(Button.Pressed, "#inc")
    def add(self):
        self.counter += 1

    @on(Button.Pressed, "#dec")
    def dec(self):
        self.counter -= 1


if __name__ == "__main__":
    MyApp().run()
```

运行起来，就可以直接看到内容的变化了：

![Peek 2026-06-19 17-29](../../../../../_attachments/Peek%202026-06-19%2017-29-20260619172954-9fju58b.gif)

它的工作原理，官方说的很清楚：当修改一个响应式属性时，Textual 会记录下来它变化了，并且通过调用组件的 render() 方法自动刷新以获取更新后的内容。

对比一下普通的属性：

||普通属性 `self.x = 1`|响应式属性 `x = reactive(1)`|
| --------------| ------------------| -----------------------|
|赋值|普通的修改值|改值 + 触发后续机制|
|改完界面会变吗|不会，需要手动刷新|会，自动重绘|
|能否监听变化|不能|能（watch 方法）|
|能否校验、派生|不能|能（validate、compute）|

## 自动刷新的两条规则

reactive 有两个聪明的细节，理解他们能够避免困惑。

### 合并刷新

如果一次改了多个响应式属性，Textual 只会做一次刷新，把更新降到最少。

```py
def reset(self):
    self.x = 0  # 不会立刻刷新
    self.y = 0  # 也不会
    self.z = 0  # 三次改动最后合并成一次刷新
```

### 值没变就不刷新

Textual 会检查值是否真的变了，赋一个和原来相同的值，不会触发不必要的更新。

```py
self.who = "World"
self.who = "World"  # 值没变，第二次赋值不会引起刷新
```

### 内容变了 vs 尺寸变了

需要注意，默认的刷新内容只更新内容，不会重写计算尺寸。

如果需要让组件的大小随着尺寸变化，则需要增加一个属性：`layout`。

```py
# 如果变长会让组件需要变宽，必须告诉 Textual 重新布局
who = reactive("World", layout=True)  # layout=True 让尺寸变化也被处理
```

不加的话，会出现奇怪的问题。

## reactive 的四大能力

reactive 远远不止自动刷新，它还有四类方法，按照命名挂上就会自动生效。

### watch

定义 `watch_<属性名>` 方法，属性一变就会自动调用：

```py
from textual.app import App, ComposeResult
from textual.widgets import Button, Label
from textual.reactive import reactive
from textual import on


class MyApp(App):
    # 定义响应式属性
    counter = reactive(0, init=False)
    first_time = True

    def compose(self) -> ComposeResult:
        yield Label(f"Counter: {self.counter}", id="counter_label")
        yield Button("+", id="inc")
        yield Button("-", id="dec")

    # 通过 watch 修改属性
    def watch_counter(self):
        # 首次初始化，可能找不到 直接跳过
        if self.first_time:
            self.first_time = False
            return
        self.query_one("#counter_label", Label).update(f"Counter: {self.counter}")

    @on(Button.Pressed, "#inc")
    def add(self):
        self.counter += 1

    @on(Button.Pressed, "#dec")
    def dec(self):
        self.counter -= 1


if __name__ == "__main__":
    MyApp().run()
```

这样的展示效果仍然是一样的。

### validate

定义 `validate_<属性名>`，在值被真正设置前拦截，返回修正后的值：

```py
class Volume(Widget):
    level = reactive(50)

    def validate_level(self, value: int) -> int:
        # 把音量强制夹在 0~100，外界怎么赋值都越不了界
        return max(0, min(100, value))
```

### compute

定义 `compute_<属性名>`，它的值由其他响应式属性算出来，并且会被缓存，依赖变了才重新计算：

```py
class Color(Widget):
    red = reactive(0)
    green = reactive(0)
    blue = reactive(0)
    # color 由 rgb 三个分量自动算出
    def compute_color(self) -> str:
        return f"rgb({self.red},{self.green},{self.blue})"
```

任何一个分量发生变化，color 都会重新计算。

### recompose

前面的刷新是更新现有组件的内容，但是有的时候，我们希望直接重建一批子组件。给 reactive 设置 recompose 为 True 以后，值变化时会重新跑 compose：

```py
time = reactive(0.0, recompose=True)  # time 变化时重新 compose
```

这种方式下，属性变化时应用会重新 compose，用新实例替换旧组件，连 watch 方法都不需要，因为新实例本来就会显示新值。这个适合结构会变的场景，不适合高频更新。

## reactive 与 var

有的时候想要 reactive 的能 watch、能 validate 的能力，但是不想要触发刷新、布局的变化，这个时候就使用 var：

```py
from textual.reactive import reactive, var

class Counter(Widget):
    display_count = reactive(0)   # 会刷新界面
    internal_flag = var(False)    # 不刷新，但仍能 watch
```

官方说明：如果你不想让某个属性触发刷新或布局，但是仍然想要其他响应式能力，可以从 textual.reactive 导入 var。可以类比 React 的 useState 和 useRef 的区别。

## reactive 与消息怎么选

区别主要是在于语义：

||消息|响应式属性|
| ----| ------------------------| --------------------------------|
|语义|发生了一件事情|一份数据是某个值|
|典型|按钮被按、提交、选中某项|当前选中项、当前音量、是否加载中|
|方向|子 -> 上层冒泡|状态可被多方读取|
|类比|门铃响了一下|温度计持续读数|

用户点击了保存是消息，判断文档是否已修改是 reactive 状态，两者经常配合。
