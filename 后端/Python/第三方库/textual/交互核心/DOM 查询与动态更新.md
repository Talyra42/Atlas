## 为什么需要手动查找组件

有了 reactive 自动刷新，为什么还需要手动去找组件、操作组件呢？

因为 reactive 管理的是一个组件根据自己的状态更新自己，但是实际开发中可能会出现：A 组件发生了事情，我要去操作 B 组件；或者是界面结构本身变化。这些 reactive 管不了，必须要精准定位到目标组件再动手。

这就引出了 DOM 查询。回想前面强调的 DOM 树，就可以通过选择器把组件选中了。

## 两个核心查询方法

最常用的就两个，`query_one` ​和 `query`，分别用来定位某一个或者是某一批。

```py
from textual.widgets import Button, Label, Input

class MyApp(App):
    def on_mount(self) -> None:
        # query_one：找"唯一的一个"，找不到或找到多个都会报错
        label = self.query_one("#title")             # 按 id 找
        label = self.query_one("#title", Label)      # 加类型：拿到的就是 Label 类型
        btn = self.query_one(Button)                 # 按类型找（前提是只有一个 Button）

        # query：找"一批"，返回可遍历的集合，找不到返回空集合不报错
        for inp in self.query(Input):                # 所有 Input
            inp.value = ""                           # 批量清空
        for btn in self.query(".danger"):            # 所有带 danger class 的
            btn.disabled = True
```

两者的区别如下：

||`query_one`|`query`|
| --------| ------------------| ----------------|
|返回|单个组件|组件集合|
|找不到|抛异常|返回空集合|
|找到多个|抛异常|全部返回|
|用途|确认只有一个，获取|批量操作一组组件|

第二个参数传递组件类型是个好习惯，可以实现类似于泛型的效果。

## 选择器

和之前的 TCSS 是一个东西，直接拿来用就可以了：

```py
self.query_one("#submit")            # id 选择器
self.query(".item")                  # class 选择器
self.query(Button)                   # 类型选择器
self.query("#sidebar Button")        # 后代：sidebar 里的所有 Button
self.query("Input.required")         # 组合：带 required class 的 Input
```

同时，可以进行链式操作：

```py
self.query(Button).first()              # 第一个
self.query(Button).last()               # 最后一个
self.query(".tab").add_class("hidden")  # 给一批组件批量加 class
self.query(Input).filter(".active")     # 在结果里再过滤
```

## 查询范围

一个容易忽略，但是重要的点：从哪里发起查询，决定了搜索的范围。

```py
# 从 self（App）查：搜索整棵树
self.query(Button)

# 从某个容器查：只搜索那个容器内部的子树
sidebar = self.query_one("#sidebar")
sidebar.query(Button)  # 只找 sidebar 里面的 Button，不含外面的
```

呼应了组件树的结构，查询是从某个节点往下找它的后代，在自定义组件内部，查询的就是这个组件的子树，不会去外面查询同类的组件。

## 动态增删组件

前面都是找到以后操作，更进一步就是直接修改组件树本身了：新增、移除组件。

### 新增

我们通过 mount 方法来挂载新的组件到已有组件上面：

```py
from textual.widgets import Label

class TodoApp(App):
    def compose(self) -> ComposeResult:
        yield Input(placeholder="输入待办，回车添加")
        yield Vertical(id="list")        # 空容器，待办项动态加进来

    def on_input_submitted(self, event: Input.Submitted) -> None:
        # 用户回车时，动态创建一个新组件挂进列表容器
        new_item = Label(event.value)
        self.query_one("#list").mount(new_item)   # mount = 挂载到树上
        event.input.value = ""                     # 清空输入框
```

同时，这个 mount 方法还可以控制组件挂载的位置：

```py
container.mount(widget)                  # 默认加到末尾
container.mount(widget, before=other)    # 加到某组件前面
container.mount(widget, after=other)     # 加到某组件后面
```

### 移除

和获取一样，通过 CSS 选择器选中，然后移除：

```py
def delete_item(self):
    item = self.query_one("#target")
    item.remove()                # 把这个组件从树上摘掉，界面随之消失

# 批量移除
self.query(".done").remove()     # 移除所有已完成项
```

## mount 是异步操作

一个需要知道的点，mount 是异步操作的。组件不是调用 mount 的一瞬间就完全就绪了，它需要走挂载的流程。

后果是，如果 mount 之后立刻去 query 刚才挂载的组件，可能查不到。

```py
# ❌ 可能出问题：刚 mount 完立刻查，组件可能还没就绪
self.query_one("#list").mount(Label("新项", id="new"))
self.query_one("#new").styles.color = "red"  # 可能报找不到

# ✅ 正确：await mount（在 async 方法里），确保挂完再操作
async def add_item(self):
    await self.query_one("#list").mount(Label("新项", id="new"))
    self.query_one("#new").styles.color = "red"  # 此时安全
```

如果在普通的方法里 mount，又需要操作刚刚挂载的组件，要么把方法改成 async 并且 await，要么把后续操作放到新组件的 on_mount 里面。

## reactive 和 query 怎么配合

原则：能用 reactive 自动完成的，就不要手动 query；手动查找操作是 reactive 覆盖不到的场景的补充手段，主要是跨组件操作和结构性变化用的。

|需求|用什么|
| --------------------------------| ---------------------|
|组件根据自己的状态更新自己的显示|reactive|
|A 组件触发后要改 B 组件|query 找到 B 再操作|
|界面结构要增删|mount / remove|
|批量改一组组件的样式、状态|query 一批 + 批量操作|
