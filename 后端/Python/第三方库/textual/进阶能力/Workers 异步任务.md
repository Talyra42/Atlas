## 界面冻结问题

前面说过了，Textual 的事件循环是单线程的，任何在事件循环里处理很久的代码，都会直接阻塞渲染：

```python
# ❌ 灾难写法：点一下按钮，界面卡死好几秒
def on_button_pressed(self, event: Button.Pressed) -> None:
    data = requests.get("https://api.example.com/data")  # 同步请求，耗时 3 秒
    self.query_one("#result").update(data.text)
    # 这 3 秒里：界面完全不响应，按键无效，动画停止，看起来像崩了
```

这样是所有事件驱动 UI 框架的共同约束，前端也是一样的。耗时操作包括：网络请求、文件读写、数据库查询、重计算、`time.sleep()` 之类的，凡是需要等一会，或者是算很久的，都不能直接在时间处理里面做。

我们需要把他们交给一个，在后台跑，不会阻塞主线程的机制，这就是 Worker。

## 两类耗时任务

解决方案分为两种，对应两种不同性质的耗时任务：

|类型|性质|例子|用什么|
| ----------| --------------| --------------------------| -----------|
|I/O 等待型|大部分时间在等|网络请求、读文件、查数据库|async 协程|
|CPU 密集型|大部分时间在算|大量计算、图形处理、加解密|线程 thread|

分的原因是：等的时候 CPU 是空闲的，可以用 async 让出控制权去干别的；但是算的时候 CPU 是满载的，async 不出来，只能开一个新的线程去算，避免阻塞。

## async 协程

Textual 底层是异步的，处理方法可以写成 async。对于等待型任务，把方法改为 async，用 await 等待：

```python
import httpx  # 异步 HTTP 库（不是同步的 requests）

class MyApp(App):
    async def on_button_pressed(self, event: Button.Pressed) -> None:
        async with httpx.AsyncClient() as client:
            # await 期间，主线程被释放去处理界面，不冻结
            response = await client.get("https://api.example.com/data")
        self.query_one("#result").update(response.text)
```

关键在 await 的那里，程序在这里挂起当前任务，把主线程交还给事件循环去处理界面刷新、响应按键，等网络结果回来了再回到这里继续。所以那几秒等待里，界面仍然流畅。

## `@work` 装饰器

直接把处理方法改成 async 有局限：它仍然占用着某个「处理这个事件」的流程，而且没法方便地管理。所以 Textual 引入了一个装饰器，只要把一个方法标记为 Worker，它就会在后台独立运行，处理方法可以立刻返回。

```python
from textual import work

class MyApp(App):
    def on_button_pressed(self, event: Button.Pressed) -> None:
        self.load_data()         # 立刻返回，不等它跑完
        self.notify("开始加载…")  # 这行马上执行，界面不卡

    @work  # 标记为 Worker，在后台运行
    async def load_data(self) -> None:
        async with httpx.AsyncClient() as client:
            response = await client.get("https://api.example.com/data")
        # Worker 里可以直接更新 UI（Textual 保证线程安全）
        self.query_one("#result").update(response.text)
```

这样，事件处理就只管启动 Worker，随后立刻返回，保证界面响应；Worker 在后台慢慢跑，跑完了自己更新界面。这比 async 处理更清晰，也更可控。

## CPU 密集型用线程

对于在算的任务，可以加一个参数 `thread=True`，给他一个独立的线程：

```python
from textual import work

class MyApp(App):
    @work(thread=True)  # 在独立线程运行，不占主线程
    def heavy_compute(self) -> None:
        result = 0
        for i in range(100_000_000):  # 纯计算，CPU 密集
            result += i
        # 从线程里更新 UI 要用 post_message 或 call_from_thread（线程安全）
        self.call_from_thread(self.update_result, result)

    def update_result(self, value: int) -> None:
        self.query_one("#result").update(str(value))
```

这里需要注意，这里的 worker 是一个普通函数了，并且如果需要修改 UI，则需要使用一个 `call_from_thread` 方法，不能直接修改（线程不安全）。

## Worker 的管理能力

`@work` ​不仅仅是后台跑，还有一套管理能力，这是它比 async 强的地方：

```python
@work(exclusive=True)  # 同名 worker 只允许一个在跑，新的会取消旧的
async def search(self, keyword: str) -> None:
    ...
```

几个实用选项：

|选项|作用|典型场景|
| ----| --------------------------------------| ----------------------------------|
|`exclusive=True`|同组 worker 只保留最新的一个，旧的取消|搜索框，用户打字，只跑最后一次查询|
|`group="xxx"`|给 worker 分组管理|把相关任务归于组统一取消|
|`thread=True`|跑在线程里|重计算|

Worker 还可以查询状态，报告进度等等。配合 reactive，常见的模式是 worker 把进度写入一个 reactive 属性，进度条自动更新，异步任务和响应式刷新天然配合。
