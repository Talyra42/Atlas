一个很高级的 API 动画接口, 官网是这么写的, 应该是 2025 才可以正式使用.

![image](../../../_attachments/image-20260225155045-eijsi7t.png)

## 核心概念与基础使用

### 简介与痛点解决

View Transition API 是浏览器原生提供的一组 API, 专门用于在不同的 DOM 状态, 甚至是不同的 HTML 页面之间, 创建平滑的视觉过渡动画.

在没有这个 API 之前, 前端实现页面级或者复杂组件级的过渡动画非常复杂:

- 状态同步困难: 框架中更新状态, 页面 A 的 DOM 瞬间销毁, 页面 B 的 DOM 瞬间挂载, 为了让 A 动画退出, B 动画进入, 我们必须强行把 A 保留在 DOM 中, 直到动画结束.
- FLIP 动画计算复杂: 列表重拍, 或者一个元素从一个位置飞到另外一个位置, 我们需要手动计算改变前后的位置, 这容易导致性能问题.
- MPA (多页应用) 束手无策: 传统的原生多页跳转, 屏幕必然白屏闪烁, 完全做不了无缝动画.

而 View Transition API, 把这些复杂的 DOM, 位置计算等等, 全部交给了浏览器底层处理, 开发者只需要关心 DOM 这一件事了.

### 核心机制

View Transition API 并不是去侦听每个 DOM 的 CSS 变化, 而是直接进行快照.

它的执行流程如下:

1. 冻结: 调用 API 的时候, 浏览器瞬间冻结页面渲染
2. 旧快照: 浏览器在后台对当前视觉状态拍一张照片
3. DOM 更新: 执行提供的回调函数, DOM 瞬间发生变化 (路由切换, 元素删除, 类名改变等等)
4. 新快照: DOM 更新完毕后, 浏览器再对新的视觉状态拍一张照片
5. 构建伪元素树并且执行动画: 浏览器在页面顶层生成一棵特殊的伪元素树 (包含旧照骗和新照片), 并且默认对两张照片执行 Cross-fade (交叉淡入淡出) 动画.

这个过程中, 看到的动画其实是两张静态图片的渐变, 所以他的性能极高.

### 基础语法

核心方法是挂载在 document 上面的, 所以可以直接调用. 这里使用 React + Vite 搭建项目.

```tsx
import { useState } from "react";

const App = () => {
  // 显示的文本
  const [text, setText] = useState("Hello Transition");

  const handleClick = () => {
    // 调用document上面的方法
    document.startViewTransition(() => {
      setText("Great!");
    });
  };

  return (
    <div>
      <h1>{text}</h1>
      <button onClick={handleClick}>Change Text</button>
    </div>
  );
};

export default App;
```

直接看, 已经可以看到效果了:

![2602101620](../../../_attachments/2602101620-20260225160533-c4zmqhq.gif)

> [!tip]
> 如果这里的回调函数是一个异步函数, 那么 DOM 变更必须要让浏览器捕获到
>
> 另外, 如果包含异步操作, 也必须返回一个 Promise, 浏览器会等待 Primise 决议后再拍摄新快照.

### 兼容性问题

View Transition API 相对较新, 实际生产环境中, 我们必须采取渐进式增强策略.

浏览器支持, 展示更好的动画; 不支持就直接瞬间切换, 不能阻塞逻辑:

```ts
function performUpdate() {
  // 你的核心 UI 更新逻辑
  updateTheDOMState();
}

// 检查浏览器是否支持
if (!document.startViewTransition) {
  // 不支持：直接执行更新，不要有任何阻塞
  performUpdate();
} else {
  // 支持：包裹在 API 中执行
  document.startViewTransition(() => {
    performUpdate();
  });
}
```

## 深入 CSS 伪元素与自定义动画

我们不能局限于浏览器默认的整个页面淡入淡出, 我们要掌控动画的每个细节.

### 伪元素解析

调用 API 的时候, 浏览器会暂停页面的正常渲染, 并且在整个页面顶层构建一棵特殊的伪元素树, 所有动画其实都和 DOM 无关, 都是伪元素实现的.

这棵树的结构为:

- `::view-transition`: 所有过渡动画的根节点, 可以理解为一个覆盖在屏幕上的绝对定位的透明图层.
- `::view-transition-group(name)`: 一个容器, 默认名字为 root, 主要负责动画元素的位置和尺寸变化.
- `::view-transition-image-pair(name)`: 包裹新旧快照的容器, 用于隔离混合模式.
- `::view-transition-old(name)`: 旧状态快照, 可以理解为 DOM 变化前的一张静态图片.
- `::view-transition-new(name)`: 新状态快照, DOM 变化后的一张图片, 或者实时渲染结果.

默认来说, 浏览器给 old 应用一个 `opacity: 1 -> 0`​ 的动画, 给 new 应用一个 `opacity: 0 -> 1` 的动画. (也就是所谓的交叉淡化)

### 自定义过渡效果

既然快照已经被暴露为 css 伪元素了, 那么我们就可以像控制 div 一样, 用关键帧来控制他们了.

比如, 我们想要页面从右侧滑入:

```css
/* 自定义关键帧动画 */
@keyframes slide-out-left {
  to {
    transform: translateX(-100%);
  }
}

@keyframes slide-in-right {
  from {
    transform: translateX(100%);
  }
}

/* 覆盖默认的伪元素 */
::view-transition-old(root) {
  /* 使用动画 */
  animation: 400ms ease-in-out both slide-out-left;
}

::view-transition-new(root) {
  animation: 400ms ease-in-out both slide-in-right;
}
```

这样就实现屏幕的过渡了.

![2602101620](../../../_attachments/2602101620-20260225161925-taq8reb.gif)

### 多元素独立过渡

默认的 root 是整个屏幕, 我们可能只希望操作某几个特定的元素.

这里需要用到 `view-transition-name` 属性.

只要给一个元素给了这个属性, 浏览器就会自动识别, 并且单独创建一套对应的伪元素树, 名字就是我们自定义的名字.

```css
/* 元素的类名 */
.main-title {
  /* 自定义名字 */
  view-transition-name: my-title;
}

@keyframes slide-out-left {
  to {
    transform: translateX(-100%);
  }
}

@keyframes slide-in-right {
  from {
    transform: translateX(100%);
  }
}

/* 覆盖默认的伪元素 */
::view-transition-old(my-title) {
  /* 使用动画 */
  animation: 400ms ease-in-out both slide-out-left;
}

::view-transition-new(my-title) {
  animation: 400ms ease-in-out both slide-in-right;
}
```

然后, 就是只有这个元素进行过渡了.

![2602101620](../../../_attachments/2602101620-20260225162452-uk4fxpz.gif)

这里有两点需要注意:

1. 同一时间, 页面上不能有两个元素具有相同的 `view-transition-name`, 否则过渡失效.
2. 只要旧 DOM 中的元素和新 DOM 中的元素拥有相同的 `view-transition-name`, 浏览器就会自动实现平滑移动功能.

## 实战演练

### 实现全局主题切换功能

我们可以实现一个从鼠标点击位置, 向四周扩散的圆形遮罩过渡 (水滴扩散效果)

首先, 覆盖原本的淡入淡出效果.

```css
* {
  padding: 0;
  margin: 0;
}

/* 基础样式 */
.light {
  background-color: #f8fafc;
  color: #0f172a;
  min-height: 100vh;
}

.dark {
  background-color: #0f172a;
  color: #f8fafc;
  min-height: 100vh;
}

/* 关闭默认过渡, 把控制完全交给 js */
::view-transition-old(root),
::view-transition-new(root) {
  animation: none;
  mix-blend-mode: normal;
}

/* 确保新快照在上面 这样才能看出来效果 */
::view-transition-new(root) {
  z-index: 1;
}

::view-transition-old(root) {
  z-index: -1;
}
```

然后在代码中实现效果:

```tsx
import { useState, type MouseEvent } from "react";
import { flushSync } from "react-dom";

const App = () => {
  const [isDark, setIsDark] = useState(false);

  const toggleTheme = (e: MouseEvent) => {
    // 获取鼠标点击坐标
    const x = e.clientX;
    const y = e.clientY;

    // 计算距离
    const endRadius = Math.hypot(
      Math.max(x, window.innerWidth - x),
      Math.max(y, window.innerHeight - y),
    );

    // 兼容性降级
    if (!document.startViewTransition) {
      setIsDark(!isDark);
      return;
    }

    // 启动过渡
    const transition = document.startViewTransition(() => {
      flushSync(() => {
        setIsDark(!isDark);
      });
    });

    // 注入动态的圆形扩展动画
    transition.ready.then(() => {
      const clipPath = [
        `circle(0px at ${x}px ${y}px)`,
        `circle(${endRadius}px at ${x}px ${y}px)`,
      ];

      // 执行动画
      document.documentElement.animate(
        {
          clipPath: clipPath,
        },
        {
          duration: 500,
          easing: "ease-in-out",
          // 指定我们要把动画挂载到更新快照的状态上
          pseudoElement: "::view-transition-new(root)",
        },
      );
    });
  };

  return (
    <div
      className={isDark ? "dark" : "light"}
      onClick={toggleTheme}
      style={{
        display: "flex",
        alignItems: "center",
        justifyContent: "center",
        height: "100vh",
      }}
    >
      <h1>Click The Screen</h1>
    </div>
  );
};

export default App;
```

这样就实现了非常好看的效果了:

![2602101620](../../../_attachments/2602101620-20260225165640-yw4p9co.gif)

> [!note]
> 补充一点, 这里的 z-index 设置为 1 和 -1 就足够了, 这是顶层元素带来的特性.
>
> 这里设置的 z-index 仅仅是两个快照之间的争斗而已.

### 实现查看缩略图功能

我们需要记住的是: 如果需要实现两个不同的 DOM 元素的过渡, 只要给他们设置相同的名字就行, 剩下的都交给浏览器去做.

比如下面这个案例, 首先构建一个简单的画廊, 以及对应的查看状态展示的 DOM:

```tsx
import { useState } from "react";
import { flushSync } from "react-dom";
import "./App.css";

// 模拟图片数据
const IMAGES: IImage[] = [
  { id: 1, src: "https://picsum.photos/id/10/400/300", title: "静谧森林" },
  { id: 2, src: "https://picsum.photos/id/20/400/300", title: "办公桌面" },
  { id: 3, src: "https://picsum.photos/id/30/400/300", title: "陶瓷水杯" },
];

interface IImage {
  id: number;
  src: string;
  title: string;
}

export default function App() {
  const [activeImg, setActiveImg] = useState<IImage | null>(null);

  // 1. 打开详情页的函数
  const openDetail = (img: IImage) => {
    if (!document.startViewTransition) {
      setActiveImg(img);
      return;
    }
    document.startViewTransition(() => {
      flushSync(() => {
        setActiveImg(img); // 触发列表渲染为详情
      });
    });
  };

  // 2. 关闭详情页的函数
  const closeDetail = () => {
    if (!document.startViewTransition) {
      setActiveImg(null);
      return;
    }
    document.startViewTransition(() => {
      flushSync(() => {
        setActiveImg(null); // 触发详情渲染回列表
      });
    });
  };

  return (
    <div className="container">
      {!activeImg ? (
        <div className="grid">
          {IMAGES.map((img) => (
            <img
              key={img.id}
              src={img.src}
              alt={img.title}
              className="thumbnail"
              onClick={() => openDetail(img)}
              // 给缩略图赋予唯一的 viewTransitionName
              style={{ viewTransitionName: `gallery-img-${img.id}` }}
            />
          ))}
        </div>
      ) : (
        <div className="detail-view">
          <button onClick={closeDetail} className="back-btn">
            ← 返回列表
          </button>
          <img
            src={activeImg.src}
            alt={activeImg.title}
            className="full-image"
            onClick={closeDetail}
            // 详情页的大图，必须与缩略图的 name 绝对一致
            style={{ viewTransitionName: `gallery-img-${activeImg.id}` }}
          />
          <h2 className="title">{activeImg.title}</h2>
        </div>
      )}
    </div>
  );
}
```

对应的 css 如下 (CSS 里面没有什么重要的, 重要的是上面的逻辑代码.)

```css
/* 基础容器 */
.container {
  padding: 40px;
  max-width: 800px;
  margin: 0 auto;
  font-family: sans-serif;
}

/* 列表网格布局 */
.grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 20px;
}

.thumbnail {
  width: 100%;
  height: 200px;
  object-fit: cover;
  border-radius: 12px;
  cursor: pointer;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
}

/* 详情页布局 */
.detail-view {
  display: flex;
  flex-direction: column;
  align-items: center;
}

.full-image {
  width: 100%;
  max-width: 600px;
  height: 400px;
  object-fit: cover;
  border-radius: 20px;
  cursor: zoom-out;
  box-shadow: 0 10px 20px rgba(0, 0, 0, 0.2);
}

.back-btn {
  align-self: flex-start;
  margin-bottom: 20px;
  padding: 8px 16px;
  cursor: pointer;
}

.title {
  margin-top: 20px;
  font-size: 24px;
}
```

那么就可以看到很好的过渡动画效果了.

![2602101620](../../../_attachments/2602101620-20260225171806-wzffi79.gif)

这里的核心原理如下:

1. 点击一张图片, 浏览器发现旧快照里面有一个有名称的元素; 随后切换 DOM, 浏览器发现新 DOM 也有一个同名元素.
2. 因为名字对上了, 所以浏览器会自动给两个元素生成一段 transform 和各种变换的动画

随后就还是浏览器的活了, 自动播放对应的动画, 实现平滑的切换效果.

### TODO 列表交互功能

万物不离 TODO, 用来做案例真的蛮好的, 因为用到了蛮多东西的, 直接创建 `App.tsx`:

```tsx
import { useState } from "react";
import { flushSync } from "react-dom";
import "./App.css";

export default function App() {
  const [todos, setTodos] = useState([
    { id: 1, text: "学习 View Transition 核心机制", completed: false },
    { id: 2, text: "掌握伪元素与自定义动画", completed: false },
    { id: 3, text: "搞懂 React flushSync 的作用", completed: true },
  ]);
  const [inputValue, setInputValue] = useState("");

  // 核心封装：把状态更新逻辑包裹在过渡 API 中
  const withTransition = (updateStateCallback: () => void) => {
    if (!document.startViewTransition) {
      updateStateCallback();
      return;
    }
    document.startViewTransition(() => {
      flushSync(() => {
        updateStateCallback();
      });
    });
  };

  // 添加 Todo (排在最前面)
  const handleAdd = () => {
    if (!inputValue.trim()) return;
    withTransition(() => {
      setTodos([
        { id: Date.now(), text: inputValue, completed: false },
        ...todos,
      ]);
      setInputValue("");
    });
  };

  // 切换完成状态
  const handleToggle = (id: number) => {
    withTransition(() => {
      setTodos(
        todos.map((todo) =>
          todo.id === id ? { ...todo, completed: !todo.completed } : todo,
        ),
      );
    });
  };

  // 删除 Todo
  const handleDelete = (id: number) => {
    withTransition(() => {
      setTodos(todos.filter((todo) => todo.id !== id));
    });
  };

  // 动态排序：让已完成的固定在底部，这会触发绝妙的重排位移动画
  const sortedTodos = [...todos].sort(
    (a, b) => Number(a.completed) - Number(b.completed),
  );

  return (
    <div className="app-container">
      <h1 className="title">View Transition Todo</h1>

      <div className="input-group">
        <input
          type="text"
          value={inputValue}
          onChange={(e) => setInputValue(e.target.value)}
          onKeyDown={(e) => e.key === "Enter" && handleAdd()}
          placeholder="输入新任务并回车..."
          className="todo-input"
        />
        <button onClick={handleAdd} className="add-btn">
          添加
        </button>
      </div>

      <ul className="todo-list">
        {sortedTodos.map((todo) => (
          <li
            key={todo.id}
            className={`todo-item ${todo.completed ? "completed" : ""}`}
            // 核心魔法：给每个列表项赋予绝对唯一的 viewTransitionName
            style={{ viewTransitionName: `todo-item-${todo.id}` }}
          >
            <span className="todo-text" onClick={() => handleToggle(todo.id)}>
              {todo.text}
            </span>
            <button
              className="delete-btn"
              onClick={() => handleDelete(todo.id)}
            >
              删除
            </button>
          </li>
        ))}
      </ul>
    </div>
  );
}
```

以及对应的 css 文件:

```css
/* App.css */
* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

body {
  font-family:
    system-ui,
    -apple-system,
    sans-serif;
  background-color: #f9fafb;
  color: #111827;
}

.app-container {
  max-width: 500px;
  margin: 60px auto;
  background: white;
  padding: 30px;
  border-radius: 16px;
  box-shadow: 0 10px 25px rgba(0, 0, 0, 0.05);
}

.title {
  text-align: center;
  margin-bottom: 24px;
  font-size: 24px;
}

.input-group {
  display: flex;
  gap: 10px;
  margin-bottom: 30px;
}

.todo-input {
  flex: 1;
  padding: 12px 16px;
  border: 1px solid #e5e7eb;
  border-radius: 8px;
  font-size: 16px;
  outline: none;
}

.todo-input:focus {
  border-color: #3b82f6;
}

.add-btn {
  padding: 0 20px;
  background-color: #3b82f6;
  color: white;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  font-size: 16px;
}

.todo-list {
  list-style: none;
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.todo-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 16px;
  background-color: #ffffff;
  border: 1px solid #e5e7eb;
  border-radius: 8px;
  /* 确保浏览器能正确截取到这个元素的独立快照 */
  contain: layout;
}

.todo-item.completed {
  background-color: #f3f4f6;
  opacity: 0.6;
}

.todo-item.completed .todo-text {
  text-decoration: line-through;
  color: #6b7280;
}

.todo-text {
  flex: 1;
  cursor: pointer;
  font-size: 16px;
  user-select: none;
}

.delete-btn {
  background: #ef4444;
  color: white;
  border: none;
  padding: 6px 12px;
  border-radius: 6px;
  cursor: pointer;
  font-size: 14px;
}

/* 可选：微调全局过度动画的时间 */
::view-transition-group(*) {
  animation-duration: 0.4s;
  animation-timing-function: cubic-bezier(0.4, 0, 0.2, 1);
}
```

现在就可以看到效果了, 真的很高级!

![2602101620](../../../_attachments/2602101620-20260225173721-etyck49.gif)

这就是这个 View Transition API 的使用方式.
