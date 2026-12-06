## 样式分离的动机

前面的样式还是很丑的，那么我们怎么控制外观？

Web 开发其实很早就解决了这个问题了，答案是 CSS。Textual 直接借鉴了这个成熟方案，搞了一个 TCSS（Textual CSS）。

所以理解 TCSS 的第一句话是：它是终端版的 CSS，目的是把外观从 Python 的逻辑里分离出来；它比网页的 CSS 更加简单。

## TCSS 与 Web CSS 的关系

为什么不直接使用 CSS 呢？因为运行的环境不同，终端的画布是字符格子，不是像素。很多 Web CSS 概念在终端没有意义，也有一些是终端特有的。

|维度|Web CSS|Textual CSS|
| --------| ---------------| ----------------------------|
|单位|px、em、rem、`%`|字符单元、`%`、fr、auto|
|文件后缀|css|tcss|
|选择器|类型、`#id`​、`.class`|一样|
|颜色|完整色彩|受终端能力限制|
|字体字号|支持|不支持|
|终端特有|无|dock（停靠）、组件状态伪类等|

## 三种写样式的方式

Textual 提供了三种途径，各有各的适用场景。

### 外部 `.tcss` 文件

最推荐，用于应用整体样式。

```py
# app.py
class MyApp(App):
    CSS_PATH = "app.tcss"      # 指向外部样式文件
    def compose(self) -> ComposeResult:
        yield Button("点我", id="ok")
```

```css
/* app.tcss —— 独立的样式文件 */
Button {                /* 类型选择器：所有 Button */
    background: blue;
    color: white;
    width: 20;          /* 宽 20 个字符单元，注意没有 px */
}
#ok {                   /* id 选择器：id="ok" 的那个 */
    border: solid green;
}
```

好处就是彻底分离，还可以享受前面说过的热重载功能。

### `DEFAULT_CSS` 类属性

用于自定义组件的自带样式：

```py
from textual.widgets import Static

class Card(Static):
    DEFAULT_CSS = """
    Card {
        border: round white;
        padding: 1 2;        /* 上下 1，左右 2 */
        margin: 1;
    }
    """
```

这个就是这个组件的默认外观了，好处就是别人用的时候可以直接使用，不需要额外配置样式就有合理的样子。

### 直接修改 `.styles`

运行时动态的修改样式：

```py
def on_mount(self) -> None:
    box = self.query_one("#ok")
    box.styles.background = "red"  # 运行时动态设置
    box.styles.width = 30
```

不要用这个来写静态样式，建议只用来动态修改样式的地方。

## 选择器

选择器决定了样式作用于什么，和 CSS 一样：

```css
/* 1. 类型选择器：所有该类型的组件 */
Button { color: white; }

/* 2. id 选择器：#开头，对应组件的 id=，唯一 */
#submit { background: green; }

/* 3. class 选择器：.开头，对应组件的 classes=，可多个共享 */
.danger { background: red; }

/* 4. 后代选择器：空格分隔，"容器里面的某类组件" */
Horizontal Button { width: 10; }

/* 5. 伪类：组件处于某状态时（终端特色） */
Button:hover { background: yellow; }   /* 鼠标悬停 */
Button:focus { border: solid white; }  /* 获得焦点 */
```

优先级和 Web CSS 也是一样的，id > class > 类型。如果冲突，则更加具体的会被作用。

## 终端特有属性

这几个是最常用且和 Web 不太一样的：

```css
Widget {
    width: 30;          /* 30 个字符宽；也可 width: 50%; 或 width: auto;（按内容） */
    height: auto;       /* 高度自适应内容 */
    width: 1fr;         /* fr = 剩余空间的份数，多个 1fr 平分剩余空间 */

    padding: 1 2;       /* 内边距：上下1 左右2（单位都是字符单元） */
    margin: 1;          /* 外边距 */
    border: round green;/* 边框：样式 颜色，样式有 solid/round/double/heavy 等 */

    background: $panel; /* $开头是主题变量，跟随主题自动变色，比写死颜色好 */
    color: $text;

    content-align: center middle;  /* 内容水平居中、垂直居中 */
    dock: top;          /* 停靠：把组件钉在容器顶部，不参与滚动（终端特色） */
}
```
