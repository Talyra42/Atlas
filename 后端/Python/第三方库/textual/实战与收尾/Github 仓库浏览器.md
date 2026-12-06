## 项目目标及知识对应

实现如下流程：

- 输入关键词
- 异步搜索 Github
- 表格列出仓库
- 选中某个仓库，查看详情

其中我们会用到：

|应用的部分|知识|
| --------------------------| --------------------------------|
|应用骨架、启动、初始化|App、compose、on_mount|
|搜索框、结果表格、标题底栏|Input、DataTable、Header、Footer|
|排版美化|TCSS、布局容器|
|自定义搜索组件对外发消息|自定义 Message、post_message|
|加载中|reactive + watch|
|往表格填数据、读选中行|query|
|快捷键|BINDINGS + Action|
|仓库详情弹窗|ModalScreen + dismiss|
|异步搜索、防输入竞态|@work + httpx + exclusive|
|自动化测试|run_test + pilot|

## 空壳

安装依赖：

```bash
uv add textual textual-dev
```

然后，我们把整体架子搭建起来：

```python
from textual.app import App, ComposeResult
from textual.widgets import Header, Footer, Input, DataTable
from textual.containers import Vertical


class MyApp(App):
    TITLE = "Github 仓库浏览器"
    CSS_PATH = "App.tcss"

    BINDINGS = [("q", "quit", "退出"), ("/", "focus('search_input')", "聚焦搜索框")]

    def compose(self) -> ComposeResult:
        yield Header()
        with Vertical(id="main_container"):
            yield Input(placeholder="请输入仓库名称", id="search_input")
            yield DataTable(show_header=True, id="res_table")
        yield Footer()

    def on_mount(self):
        tb = self.query_one("#res_table", DataTable)
        tb.add_column("Title")
        tb.add_column("Stars")
        tb.add_column("Forks")
        tb.add_column("Description")
        tb.cursor_type = "row"


if __name__ == "__main__":
    MyApp().run()
```

启动后，如下：

![image](../../../../../_attachments/image-20260619212401-sf04s97.png)

## 样式

目前的看起来其实没什么东西，不好看，所以我们需要完善样式：

```css
/* ===== 整体区域 ===== */
#main_container {
    padding: 1 2;          /* 第五讲：内边距，上下1 左右2，让内容不贴边 */
    background: $surface;  /* 第五讲：用主题变量，不写死颜色，换主题自动适配 */
}

/* ===== 搜索框 ===== */
#search_input {
    margin-bottom: 1;      /* 第五讲：和下面表格隔开一行 */
    border: tall $accent;  /* 边框样式 tall + 主题强调色 */
}

/* 第五讲：伪类——搜索框获得焦点时高亮边框 */
#search_input:focus {
    border: tall $primary;
}

/* ===== 结果表格 ===== */
#res_table {
    height: 1fr;                      /* 1fr 吃满搜索框之外的剩余纵向空间 */
    border: round $primary-darken-2;  /* 圆角边框 */
    border-title-color: $accent;      /* 边框标题颜色 */
}
```

这样，我们的 TUI 看起来就美观多了：

![image](../../../../../_attachments/image-20260619213448-51jigtl.png)

## 搜索组件

目前直接使用一个 Input 能用，但是不可复用，我们可以想办法进行封装，让他变得可以复用。

这里新建一个 SearchBar 类出来：

```css
from textual.app import ComposeResult
from textual.message import Message
from textual.widget import Widget
from textual.widgets import Input
from textual import on


class SearchBar(Widget):
    DEFAULT_CSS = """
    SearchBar {
        height: auto;
    }

    #default_search_id {
        margin-bottom: 1;
        border: tall $accent;
    }

    #default_search_id:focus {
        border: tall $primary;
    }
    """

    class Submitted(Message):
        def __init__(self, value: str) -> None:
            self.value = value
            super().__init__()

    def compose(self) -> ComposeResult:
        yield Input(placeholder="请输入关键词...", id="default_search_id")

    @on(Input.Submitted, "#default_search_id")
    def handle_submit(self, e: Input.Submitted):
        self.post_message(self.Submitted(e.value))
        e.stop()
```

随后，优化一下样式文件（删除原来的）

```css
/* ===== 整体区域 ===== */
#main_container {
    padding: 1 2;          /* 第五讲：内边距，上下1 左右2，让内容不贴边 */
    background: $surface;  /* 第五讲：用主题变量，不写死颜色，换主题自动适配 */
}

/* ===== 结果表格 ===== */
#res_table {
    height: 1fr;                      /* 1fr 吃满搜索框之外的剩余纵向空间 */
    border: round $primary-darken-2;  /* 圆角边框 */
    border-title-color: $accent;      /* 边框标题颜色 */
}
```

再在 App 中进行替换：

```py
from textual.app import App, ComposeResult
from textual.widgets import Header, Footer, DataTable
from textual.containers import Vertical
from textual import on
from SearchBar import SearchBar


class MyApp(App):
    TITLE = "Github 仓库浏览器"
    CSS_PATH = "App.tcss"

    BINDINGS = [("q", "quit", "退出"), ("/", "focus('search_bar')", "聚焦搜索框")]

    def compose(self) -> ComposeResult:
        yield Header()
        with Vertical(id="main_container"):
            yield SearchBar(id="search_bar")
            yield DataTable(show_header=True, id="res_table")
        yield Footer()

    def on_mount(self):
        tb = self.query_one("#res_table", DataTable)
        tb.add_column("Title")
        tb.add_column("Stars")
        tb.add_column("Forks")
        tb.add_column("Description")
        tb.cursor_type = "row"

    @on(SearchBar.Submitted)
    def handle_search(self, e: SearchBar.Submitted):
        self.notify(e.value)


if __name__ == "__main__":
    MyApp().run()
```

这样就 OK 啦，可以输入，然后回车看看：

![image](../../../../../_attachments/image-20260619215641-6zl3puz.png)

---

这里面在写的时候容易出现几个问题：

1. 自己写的 Widget，几乎都需要在 DEFAULE_CSS 中设置 height 属性，一般来说设置为 auto。内置组件自带合理尺寸，但是定义的是没有的，可能出现贪占或者探索。
2. `@on`​ 选择器，消息必须有 `control`
   1. `@on(消息类)`：任何消息都可以，只有一个来源的时候，这个最方便
   2. `@on(消息类, "#id")`：消息必须有 control。内置消息自带，自定义消息需要自己加

3. id 是唯一 ID，绝对不能重复。如果想要表达一类，则使用 classes；想要表达唯一的某个，才用 ID。封装组件时内部 ID 取名带组件特征，天然不会撞。

## 异步搜索

搜索是需要网络请求的，网络请求是耗时操作，所以需要使用 worker。

完善的 App 代码如下：

```py
from textual.app import App, ComposeResult
from textual.widgets import Header, Footer, DataTable
from textual.containers import Vertical
from textual import on, work
from SearchBar import SearchBar
import httpx

BASE_URL = "https://api.github.com/search/repositories"


class MyApp(App):
    TITLE = "Github 仓库浏览器"
    CSS_PATH = "App.tcss"

    BINDINGS = [("q", "quit", "退出"), ("/", "focus('search_bar')", "聚焦搜索框")]

    def compose(self) -> ComposeResult:
        yield Header()
        with Vertical(id="main_container"):
            yield SearchBar(id="search_bar")
            yield DataTable(show_header=True, id="res_table")
        yield Footer()

    def on_mount(self):
        tb = self.query_one("#res_table", DataTable)
        tb.add_column("Title")
        tb.add_column("Stars")
        tb.add_column("Forks")
        tb.add_column("Description")
        tb.cursor_type = "row"

    @on(SearchBar.Submitted)
    def handle_search(self, e: SearchBar.Submitted):
        self.search_repos(e.value)

    # 专门的搜索方法，通过 work 驱动
    @work(exclusive=True)
    async def search_repos(self, keyword: str):
        # 获取表格 方便后续操作
        tb = self.query_one("#res_table", DataTable)

        try:
            async with httpx.AsyncClient() as client:
                # 获取数据
                response = await client.get(
                    BASE_URL, params={"q": keyword, "per_page": 20}
                )
                res = response.json()["items"]

                # 清空表格
                tb.clear()

                # 放入数据
                for i in res:
                    tb.add_row(
                        i["full_name"],
                        i["stargazers_count"],
                        i["forks_count"],
                        i["description"] or "",
                    )
        except Exception as err:
            self.notify(f"搜索失败：{err}", severity="error")


if __name__ == "__main__":
    MyApp().run()
```

其中需要注意：

- `add_row` 每个参数代表每一列的值，是直接传递多个参数的
- 需要加上错误处理，防止直接报错
- URL 不建议手动拼接，而是可以通过参数，让 httpx 来转义

最后效果如下：

![Peek 2026-06-19 22-14](../../../../../_attachments/Peek%202026-06-19%2022-14-20260619221510-x8pg7vc.gif)

## 详情弹窗

首先要查看详情，我们需要缓存当前的搜索结果：

```python
res = response.json()["items"]

# 缓存结果
self.repos = {i["id"]: i for i in res}
```

这里用一个字典来存结果。随后，就是点击事件了，我们推测，点击和行有关，那么通过代码自动补全，可以得到 `RowSelected` 这个事件，随后进行输出：

```py
@on(DataTable.RowSelected)
def handle_click_row(self, e: DataTable.RowSelected):
    repo = self.repos[e.row_key.value]
    self.notify(repo["full_name"])
```

这样就拿到仓库的信息了。

---

随后，就是展示弹窗，弹窗还是写一个组件出来：

```py
from textual.app import ComposeResult
from textual.screen import ModalScreen
from textual.widgets import Label, Button
from textual.containers import Vertical


class RepoDetail(ModalScreen):
    DEFAULT_CSS = """
    RepoDetail {
        align: center middle;        /* 第六讲：让 #dialog 在屏幕居中 */
    }
    #dialog {
        width: 60;                   /* 对话框固定宽度 */
        height: auto;                /* 高度随内容自适应 */
        max-width: 80%;              /* 窗口太窄时不超过 80% */
        padding: 1 2;                /* 内边距 */
        border: round $primary;      /* 圆角边框 + 主题色 */
        background: $surface;        /* 背景，主题变量 */
    }
    #dialog Label {
        margin-bottom: 1;            /* 每行之间留点空隙 */
        width: 100%;
    }
    #close_modal {
        margin-top: 1;
        width: 100%;                 /* 关闭按钮占满宽度 */
    }
    """
    BINDINGS = [("escape", "dismiss", "关闭")]

    def __init__(self, repo) -> None:
        self.repo = repo
        super().__init__()

    def compose(self) -> ComposeResult:
        with Vertical(id="dialog"):
            yield Label(f"仓库：{self.repo['full_name']}")
            yield Label(f"描述：{self.repo['description'] or '无'}")
            yield Label(f"语言：{self.repo['language'] or '未知'}")
            yield Label(f"⭐ Stars：{self.repo['stargazers_count']}")
            yield Label(f"🍴 Forks：{self.repo['forks_count']}")
            yield Label(f"Issues：{self.repo['open_issues_count']}")
            yield Label(f"链接：{self.repo['html_url']}")
            yield Button("关闭", id="close_modal")

    def on_button_pressed(self, e: Button.Pressed):
        self.dismiss()
```

这里顺便把样式写好了，随后完善一下 App，打开这个弹窗：

```py
@on(DataTable.RowSelected)
def handle_click_row(self, e: DataTable.RowSelected):
    repo = self.repos[e.row_key.value]
    self.push_screen(RepoDetail(repo))
```

效果如下：

![image](../../../../../_attachments/image-20260619224328-0pq6djh.png)

至此，我们的一个简单但是完整的 TUI 程序就写好了！

## 测试

测试需要用到 pytest 框架，所以先安装依赖：

```bash\
uv add --dev pytest pytest-asyncio
```

随后修改一下 `pyproject.toml`，加上一段配置：

```toml
[tool.pytest.ini_options]
asyncio_mode = "auto"
```

这是为了让 pytest 自动把 async 测试函数当作异步测试跑，不需要每个都写一个注解了。

随后，编写测试文件 `test_app.py`：

```py
import pytest
from textual.widgets import DataTable

from App import MyApp
from RepoDetail import RepoDetail


FAKE_RESPONSE = {
    "items": [
        {
            "id": 1,
            "full_name": "Textualize/textual",
            "stargazers_count": 25000,
            "forks_count": 800,
            "open_issues_count": 100,
            "description": "终端 UI 框架",
            "language": "Python",
            "html_url": "https://github.com/Textualize/textual",
        },
        {
            "id": 2,
            "full_name": "Textualize/rich",
            "stargazers_count": 48000,
            "forks_count": 1700,
            "open_issues_count": 50,
            "description": None,
            "language": None,
            "html_url": "https://github.com/Textualize/rich",
        },
    ]
}


class FakeResponse:
    def raise_for_status(self):
        pass

    def json(self):
        return FAKE_RESPONSE


class FakeAsyncClient:
    async def __aenter__(self):
        return self

    async def __aexit__(self, *args):
        return False

    async def get(self, *args, **kwargs):
        return FakeResponse()


@pytest.fixture
def mock_httpx(monkeypatch):
    import httpx

    monkeypatch.setattr(httpx, "AsyncClient", FakeAsyncClient)


async def test_search_fills_table(mock_httpx):
    app = MyApp()
    async with app.run_test() as pilot:
        search = app.query_one("#default_search_id")
        search.focus()
        await pilot.press(*"textual")
        await pilot.press("enter")

        await pilot.pause()

        table = app.query_one("#res_table", DataTable)
        assert table.row_count == 2
        assert len(app.repos) == 2


async def test_row_selected_pushes_detail(mock_httpx):
    app = MyApp()
    async with app.run_test() as pilot:
        app.query_one("#default_search_id").focus()
        await pilot.press(*"textual")
        await pilot.press("enter")
        await pilot.pause()

        table = app.query_one("#res_table", DataTable)
        table.focus()
        await pilot.press("enter")
        await pilot.pause()

        assert isinstance(app.screen, RepoDetail)

        await pilot.press("escape")
        await pilot.pause()
        assert not isinstance(app.screen, RepoDetail)
```

接下来，就可以运行测试了：

```bash
uv run pytest -v
```

![image](../../../../../_attachments/image-20260619225349-j5yq4qg.png)

全部 Pass，一切正常。
