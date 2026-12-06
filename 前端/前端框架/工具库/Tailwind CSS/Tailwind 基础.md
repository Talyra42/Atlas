## 基础使用

### 快速开始

Tailwind CSS 的配置非常简单, 就是安装, 引入, 然后就可以开始工作了.

这里用一个 React 项目吧, 感觉 React 结合 Tailwind 会更舒服一些. (毕竟之前 React 结合样式还需要顶部 import, 如果真的可以省略这个步骤, 那真的会方便非常多了.)

首先, 还是直接使用 Vite 创建一个 React 项目, 这里不多说.

```txt
PS E:\> pnpm create vite tailwind-study
.../19c55714c88-54f8                     |   +1 +
.../19c55714c88-54f8                     | Progress: resolved 1, reused 1, downloaded 0, added 1, done
│
◇  Select a framework:
│  React
│
◇  Select a variant:
│  TypeScript
│
◇  Use Vite 8 beta (Experimental)?:
│  No
│
◇  Install with pnpm and start now?
│  No
│
◇  Scaffolding project in E:\WorkSpace\Test\tailwind-study...
│
└  Done. Now run:

  cd tailwind-study
  pnpm install
  pnpm dev
```

这里可以使用 VSCode 或者 WebStorm 打开, WebStorm 本身就自带了 Tailwind CSS 的扩展, 可以很方便的识别语法; VSCode 需要下载一个插件:

![image](../../../../_attachments/image-20260213132138-1v8d2vx.png)

随后, 我们需要在项目中安装 tailwind css 的依赖:

```bash
pnpm add tailwindcss @tailwindcss/vite
```

由于这里使用 Vite, 所以还需要添加一下插件, 直接修改 `vite.config.ts`:

```ts
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";
import tailwindcss from "@tailwindcss/vite";

export default defineConfig({
  plugins: [react(), tailwindcss()],
});
```

另外, 都说了这个是 css, 自然需要引入一下. 可以删除所有的自带的样式文件, 只保留一个 css 文件, 并且写入:

```css
@import "tailwindcss";
```

---

另外, 为了让编辑器知道我们正在使用 Tailwind CSS, 可以加一个配置文件: `tailwind.config.js`, 直接在项目根目录即可.

```js
/** @type {import('tailwindcss').Config} */
export default {
  // 确保包含了 index.html 和 src 下的所有 js/ts/jsx/tsx 文件
  content: ["./index.html", "./src/**/*.{js,ts,jsx,tsx}"],
  theme: {
    extend: {},
  },
  plugins: [],
};
```

这样应该就可以激活代码提示了.

为了方便, 这里直接修改 `App.tsx` 了. 我们可以修改为如下代码:

```tsx
const App = () => {
  return <h1 className="text-3xl font-bold text-blue-400">Hello World</h1>;
};

export default App;
```

就这样, 已经可以看到效果了:

![image](../../../../_attachments/image-20260213134304-gybkudv.png)

这就是 Tailwind CSS 的方便之处, 不需要命名, 直接描述我们想要的效果.

### 颜色与文字

这是写出任何页面的基础. 这里需要注意, Tailwind CSS 中, 几乎所有的类名都是缩写.

#### 颜色

这里我们需要了解一下 Tailwind CSS 的严格的三段式语法:

```txt
{属性前缀}-{语义/数值}-{可选修饰符}
```

对于颜色来说, 我们的格式就是 `位置-颜色名-深浅度`, Tailwind 中对颜色进行了 0~1000 的拆分. (色阶系统)

这里的位置, 有下面这几种:

- `text-`: 文本颜色
- `bg-`: 背景颜色
- `border-`: 边框颜色
- `ring-`: 外圈颜色

颜色名, 就是类似于 red, blue, green 这种纯名字, 而不是十六进制颜色.

深浅度, 大概分为下面这几种:

- 50~400: 亮色, 适合浅色背景
- 500: 基准色, 最纯正的颜色
- 600~950: 深色, 适合文字或者高对比度背景

可以直接上代码:

```tsx
const App = () => {
  return (
    <div>
      <div className="text-blue-100">Hello World</div>
      <div className="text-blue-200">Hello World</div>
      <div className="text-blue-300">Hello World</div>
      <div className="text-blue-400">Hello World</div>
      <div className="text-blue-500">Hello World</div>
      <div className="text-blue-600">Hello World</div>
      <div className="text-blue-700">Hello World</div>
      <div className="text-blue-800">Hello World</div>
      <div className="text-blue-900">Hello World</div>
    </div>
  );
};

export default App;
```

![image](../../../../_attachments/image-20260213135208-cch2gue.png)

对于文本来说, 边框可能看不出来, 剩下的属性可以多多尝试了.

#### 字体大小

字体的大小是非线性的, tailwind 放弃了这种数字的写法, 而是直接按照衣服的尺码来进行定义.

这里的大小按照 `text-{尺码}` 来写. 这里的尺码有:

- `xs`: 12px
- `sm`: 14px
- `base`: 16px
- `lg`: 18px
- `xl`: 20px
- `2xl`​ ~ `9xl`: 越来越大.

我们构建网页的时候, 不要想多少像素, 而是要思考层级安排.

- 辅助文字使用 `text-sm`
- 正文使用 `text-base`
- 大标题使用 `text-3xl`

如下, 直接使用代码进行对照:

```tsx
const App = () => {
  return (
    <div>
      <div className="text-blue-100 text-sm">Hello World</div>
      <div className="text-blue-200 text-sm">Hello World</div>
      {/* Base 也是默认字体大小, 可以不写 */}
      <div className="text-blue-300 text-base">Hello World</div>
      <div className="text-blue-400 text-lg">Hello World</div>
      <div className="text-blue-500 text-xl">Hello World</div>
      <div className="text-blue-600 text-2xl">Hello World</div>
      <div className="text-blue-700 text-3xl">Hello World</div>
      <div className="text-blue-800 text-4xl">Hello World</div>
      <div className="text-blue-900 text-5xl">Hello World</div>
    </div>
  );
};

export default App;
```

![image](../../../../_attachments/image-20260213135907-n4ye1k9.png)

#### 字体权重

就是形容一个字体的粗细, 如果还是使用数字, 那我们真的很不好区分. 所以 Tailwind 也是进行了抽象, 抽象成了一些日常的英文单词.

这里的模板为: `font-{形容词}`

- `font-thin`: 100
- `font-light`: 300
- `font-normal`: 400, 也是默认大小
- `font-medium`: 500
- `font-semibold`: 600, 半粗, 适合做标题
- `font-bold`: 700, 粗体
- `font-black`: 900, 极粗

```tsx
const App = () => {
  return (
    <div>
      <div className="text-blue-100 text-sm font-thin">Hello World</div>
      <div className="text-blue-200 text-sm font-light">Hello World</div>
      <div className="text-blue-300 text-base font-normal">Hello World</div>
      <div className="text-blue-400 text-lg font-medium">Hello World</div>
      <div className="text-blue-500 text-xl font-semibold">Hello World</div>
      <div className="text-blue-600 text-2xl font-bold">Hello World</div>
      <div className="text-blue-700 text-3xl font-black">Hello World</div>
    </div>
  );
};

export default App;
```

![image](../../../../_attachments/image-20260213140732-r7rjfr3.png)

### 空间与间距

之前来说, 我们写一个 css, 可能还需要不断地考虑 margin 10px 还是 15 px, 如果使用 Tailwind 的话, 就可以直接使用定好的黄金比例了.

这里有一个规律需要记住: `1 = 0.25rem ≈ 4px`​, 另外这里的公式为: `{属性}{方向}-{尺寸}`

其中, 属性有:

- `p`: Padding, 内边距
- `m`: Margin, 外边距

方向有:

- `t`: Top
- `b`: Bottom
- `l`: Left
- `r`: Right
- `x`: X 轴, 就是左右
- `y`: Y 轴, 就是上下
- `<无方向>`: 代表四个方向全部

例如下面的代码:

```tsx
const App = () => {
  // 最外层 padding 40px,
  return (
    <div className="p-10 bg-gray-500">
      {/* padding 4 的内部填充, 下方的4外边距 */}
      <div className="bg-white p-4 mb-4"></div>

      <div className="bg-blue-600 p-4"></div>

      <div className="w-32 bg-blue-300 mx-auto mt-4 text-white">水平居中</div>
    </div>
  );
};

export default App;
```

![image](../../../../_attachments/image-20260213165351-mrfrivg.png)

如图, 这里的水平居中就是使用 `mx-auto` 实现的.

### 尺寸

也就是宽度和高度, 在这里直接简写为了 `w`​ 和 `h`.

这里还是遵循 4px 规律, 1 约等于 4px.

#### 固定宽度

就是直接写在后面, 比如:

- `w-4`: 16px
- `w-64`: 256px

#### 百分比宽度

Tailwind 十分贴心, 这里也有百分比写法. 比如:

- `w-1/2`: 二分之一的宽度
- `w-1/3`: 三分之一的宽度
- `w-full`: 100% 宽度
- `w-screen`: 100vw

> 高度同理, 不过高度的 100% 需要有父容器高度才会生效, 和正常的 CSS 一样.

```tsx
const App = () => {
  return (
    <div className="w-full bg-slate-200 p-4 space-y-4">
      <div className="w-full bg-blue-500 text-white">w-full (100%)</div>
      <div className="w-1/2 bg-blue-500 text-white">w-1/2 (50%)</div>
      <div className="w-1/3 bg-blue-500 text-white">w-1/3 (33%)</div>
      <div className="w-25 bg-red-500 text-white">
        自定义: w-25, 也可以等效于 w-[100px]
      </div>
    </div>
  );
};

export default App;
```

![image](../../../../_attachments/image-20260213165930-cerx5gd.png)

这种任意值就是我们实在找不到想要的东西的时候, 直接自己造一个出来.

### 圆角

圆角的规律仍然是衣服尺码的规律, 按照 `rounded-{尺码}` 的语法实现.

这里的尺码有:

- `none`: 直角
- `sm`: 2px 小圆角
- `<不写>`: 4px 标准圆角
- `md`: 6px
- `lg`: 8px
- `xl`: 12px, 常用于卡片设计
- `full`: 9999px, 就是圆形或者两边半圆

```tsx
const App = () => {
  return (
    <div className="p-10 flex gap-4">
      <div className="w-20 h-20 bg-blue-500 rounded-sm">sm</div>
      <div className="w-20 h-20 bg-blue-500 rounded">base</div>
      <div className="w-20 h-20 bg-blue-500 rounded-lg">lg</div>
      <div className="w-20 h-20 bg-blue-500 rounded-2xl">2xl</div>
      {/* 正方形 + rounded-full = 圆形 */}
      <div className="w-20 h-20 bg-blue-500 rounded-full flex items-center justify-center text-white">
        圆形
      </div>
    </div>
  );
};

export default App;
```

![image](../../../../_attachments/image-20260213170323-qqwyf09.png)

### Flexbox

现代网络布局的核心, 在网页布局中十分重要.

这里主要分为:

1. 开启 Flex 布局: `flex`
2. 主轴对其 (Justify): `justify-{位置}`
   1. `start`: 默认
   2. `center`: 居中
   3. `between`: 两端对其, 中间留空
   4. `end`: 和默认反过来
3. 交叉轴对其 (Items): `item-{位置}`
   1. `center`: 垂直居中对其
   2. `start`: 起始位置
4. 间距 (Gap): `gap-{尺寸}` 这里仍然遵循 4px 规律

会这些, 就可以实现一些好看的东西了:

```tsx
const Card = () => {
  return (
    // 白色背景、圆角、阴影(shadow)、内边距、限制宽度、水平居中
    <div className="bg-white rounded-xl shadow-lg p-6 max-w-sm mx-auto border border-gray-100">
      {/* Flex 布局：让头像和文字左右排布 */}
      <div className="flex items-center gap-4">
        {/* 左侧：头像 (圆形、固定宽高) */}
        <div className="w-16 h-16 bg-blue-100 rounded-full flex items-center justify-center text-2xl">
          🤖
        </div>

        {/* 右侧：文字信息 */}
        <div>
          <div className="text-xl font-bold text-gray-900">Tailwind 学习者</div>
          <p className="text-gray-500 text-sm">前端开发工程师</p>
        </div>
      </div>

      <hr className="my-4 border-gray-200" />

      <p className="text-gray-600">
        Tailwind CSS 真的太好用了！我只需要像搭积木一样组合
        class，就能写出这么漂亮的卡片。
      </p>

      <button className="mt-4 w-full bg-blue-500 text-white font-semibold py-2 rounded-lg">
        关注我
      </button>
    </div>
  );
};

const App = () => {
  return (
    // 这里就实现了居中效果
    <div className="bg-gray-50 h-screen flex items-center justify-center">
      <Card />
    </div>
  );
};

export default App;
```

网页中效果如下:

![image](../../../../_attachments/image-20260213171755-rx8ngmv.png)

## 用户交互

### 状态前缀

在 Tailwind 中处理交互的效果, 最核心的就是这样的一个冒号语法.

通用来说, 就是: `{状态}:{原本的语法}`

这么说, 如果我们记住了之前的, 比如背景色为红色, 则悬停变红为: `hover:bg-red-500`.

#### Hover 和 Active

最常用的三个状态, 覆盖了 90% 的交互场景

Hover 是鼠标移上去的样式, active 是鼠标按下的样式.

可以实现一个现代化的按钮:

```tsx
const Button = () => {
  return (
    <div className="p-10 flex flex-col gap-4 items-start">
      {/* 1. bg-blue-500: 默认背景
         2. hover:bg-blue-600: 悬停变深
         3. active:bg-blue-700: 按下更深
         4. text-white: 白字
         5. px-6 py-2 rounded-lg: 形状
         6. transition-all: 开启过渡动画
         7. duration-300: 动画持续 300ms
         8. active:scale-95: 按下时缩小到 95%
      */}
      <button
        className="
        bg-blue-500 text-white px-6 py-2 rounded-lg font-semibold
        hover:bg-blue-600
        active:bg-blue-700 active:scale-95
        transition-all duration-300
      "
      >
        点击我试试
      </button>

      {/* 这是一个没有 transition 的反面教材，你会发现闪烁很生硬 */}
      <button
        className="
        bg-red-500 text-white px-6 py-2 rounded-lg
        hover:bg-red-600
      "
      >
        我是生硬的按钮
      </button>
    </div>
  );
};

export default Button;
```

![2602101620](../../../../_attachments/2602101620-20260213174520-l790aan.gif)

一般来说, 我们的交互逻辑为: 默认浅 -> 悬停深 -> 按下更深.

#### Focus 和 Ring

原生 HTML 输入框选中的时候, 那个框框一般都很丑, 这里就可以使用 ring 来替代了.

一般来说分为三步:

1. `outline-none`: 去掉原生的外边框
2. `focus:ring-2`: 聚焦的时候显示 2px 的光环
3. `focus:ring-blue-300`: 设置光环的颜色

这里的光环真的很高级, 并且是可以和动画进行联动的.

```tsx
const InputDemo = () => {
  return (
    <div className="p-10">
      <input
        type="text"
        placeholder="请输入内容..."
        className="
          border border-gray-300 rounded-lg px-4 py-2 w-64
          outline-none
          focus:border-blue-500
          focus:ring-4 focus:ring-blue-200
          transition duration-200
        "
      />
    </div>
  );
};

export default InputDemo;
```

![image](../../../../_attachments/image-20260213174805-t23rkx3.png)

### 父子联动

如果我们需要: 鼠标悬停在一个卡片上, 卡片里面的标题变色.

这种我们需要使用两个积木进行配合, 首先给父元素添加一个 `group`​ 类名, 然后给子元素加上 `group-hover:{样式}`.

```tsx
const App = () => {
  return (
    <div className="bg-gray-200 w-screen h-screen flex justify-center items-center">
      {/* 卡片 */}
      <div className="w-100 h-80 bg-white border border-gray-300 rounded-2xl shadow-2xl flex justify-center items-center group">
        {/* 标题 */}
        <div className="text-blue-500 text-3xl font-bold group-hover:text-red-500">
          Hello Title!
        </div>
      </div>
    </div>
  );
};

export default App;
```

![2602101620](../../../../_attachments/2602101620-20260213180144-rqvf0ay.gif)

## 暗黑模式

### 原理

在 Tailwind 中, 如果我们需要让一个组件支持暗黑模式, 只需要加一个前缀 `dark:xxx` 即可.

然后, 我们只要给 html 标签添加一个 `class="dark"` 就可以让暗黑模式生效了.

### 实现

这里使用 Vite, 所以需要再配置一下, 这里修改 `tailwind.config.js`, 添加一行配置:

```js
/** @type {import('tailwindcss').Config} */
export default {
  // 配置黑夜模式 旧版本是class, 新版本是这个
  // 这代表, 只有 HTML 元素上有dark类名的时候, 才应用暗黑模式.
  darkMode: "selector",

  content: ["./index.html", "./src/**/*.{js,ts,jsx,tsx}"],
  theme: {
    extend: {},
  },
  plugins: [],
};
```

另外, 我们需要编写一个 Hook, 因为要直接操作整个 HTML. 这里就叫做 `useTheme.ts`:

```ts
import { useEffect, useState } from "react";

export const useTheme = () => {
  // 初始化状态：先看看本地存没存，没存就默认 'light'
  const [theme, setTheme] = useState(localStorage.getItem("theme") || "light");

  // 监听 theme 变化
  useEffect(() => {
    const root = window.document.documentElement; // 获取 <html /> 标签

    // 先把旧的移除，防止混乱
    root.classList.remove("light", "dark");

    // 添加新的类名
    root.classList.add(theme);

    // 保存到本地存储
    localStorage.setItem("theme", theme);
  }, [theme]); // 当 theme 变化时执行

  // 提供一个切换函数
  const toggleTheme = () => {
    setTheme((prev) => (prev === "dark" ? "light" : "dark"));
  };

  return { theme, toggleTheme };
};
```

然后就可以写代码了, 比如这里还是 `App.tsx`:

```tsx
import { useTheme } from "./hooks/useTheme";

const App = () => {
  const { theme, toggleTheme } = useTheme();

  return (
    // 最外层容器：这是演示暗黑模式的最佳场所
    // bg-gray-100: 亮色背景
    // dark:bg-gray-900: 暗黑背景 (记得加上这个！)
    // dark:text-white: 暗黑模式下文字变白
    // transition-colors duration-300: 让黑白切换像丝绸一样顺滑
    <div
      className="min-h-screen flex flex-col items-center justify-center p-4
                    bg-gray-100 dark:bg-gray-900 dark:text-white
                    transition-colors duration-300"
    >
      {/* 这里的卡片也需要适配 */}
      <div className="bg-white dark:bg-slate-800 p-8 rounded-2xl shadow-xl w-full max-w-md border border-gray-200 dark:border-slate-700 transition-all">
        <div className="flex justify-between items-center mb-6">
          <h1 className="text-3xl font-bold">
            {theme === "dark" ? "🌙 暗黑模式" : "☀️ 明亮模式"}
          </h1>

          {/* 切换按钮 */}
          <button
            onClick={toggleTheme}
            className="p-2 rounded-lg bg-gray-200 dark:bg-slate-700 hover:bg-gray-300 dark:hover:bg-slate-600 transition-colors"
          >
            {/* 简单的 emoji 图标切换 */}
            {theme === "dark" ? "切换到白天 ☀️" : "切换到黑夜 🌙"}
          </button>
        </div>

        <p className="text-gray-600 dark:text-gray-300 mb-6">
          这是一段测试文本。在 Tailwind 中，你只需要在想要变化的属性前加上
          <code className="bg-gray-100 dark:bg-slate-900 px-1 py-0.5 rounded mx-1 font-mono text-pink-500">
            dark:
          </code>
          前缀。
        </p>

        {/* 一个示例列表 */}
        <div className="space-y-3">
          <div className="h-10 rounded bg-blue-100 dark:bg-blue-900/30 flex items-center px-4 text-blue-700 dark:text-blue-300">
            我是第一行
          </div>
          <div className="h-10 rounded bg-blue-100 dark:bg-blue-900/30 flex items-center px-4 text-blue-700 dark:text-blue-300">
            我是第二行
          </div>
        </div>

        <div className="mt-8 pt-6 border-t border-gray-100 dark:border-slate-700">
          <button className="w-full py-3 bg-blue-600 hover:bg-blue-700 text-white rounded-xl font-medium shadow-lg shadow-blue-500/30">
            立即体验
          </button>
        </div>
      </div>
    </div>
  );
};

export default App;
```

![image](../../../../_attachments/image-20260213181317-n5y368c.png)

### 解决问题

如果这里用的是 V4 版本, 其实是无法切换的, 这是因为 Tailwind v4 默认忽略 JS 配置，而是直接跟随了“电脑系统”主题。

为了解决, 分为两步, 首先在那个唯一的 css 文件中, 添加一行代码:

```css
@import "tailwindcss";

@variant dark (&:where(.dark, .dark *));
```

然后再解决一个闪烁问题 (如果本地是黑夜, 刷新后会从白天到黑夜闪烁).

只要在 `index.html` 中添加一段读取的代码就好:

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <link rel="icon" type="image/svg+xml" href="/vite.svg" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>tailwind-study</title>
  </head>
  <body>
    <div id="root"></div>
    <script>
      // 防止闪烁
      if (
        localStorage.theme === "dark" ||
        (!("theme" in localStorage) &&
          window.matchMedia("(prefers-color-scheme: dark)").matches)
      ) {
        document.documentElement.classList.add("dark");
      } else {
        document.documentElement.classList.remove("dark");
      }
    </script>
    <script type="module" src="/src/main.tsx"></script>
  </body>
</html>
```

至此, 黑夜模式真正的实现了.

![2602101620](../../../../_attachments/2602101620-20260213181617-73plusz.gif)

## 响应式布局

### 核心思想

日常开发的时候, 我们经常先开发电脑版网站, 再开发手机版网站.

但是, Tailwind 的理念不同, Tailwind 是移动端优先的.

我们写的所有样式, **<u>默认都是给小屏幕看的</u>**, 只有当屏幕变大一些的时候, 才会覆盖新的样式; 而不是优先大样式, 再小样式.

这里的公式为: `{断点前缀}:{样式}`, 只有屏幕宽度大于等于这个断点, 才会应用这个样式.

### 常用断点

Tailwind 中预设了 5 个标准的断点, 也是分别对应了不同的屏幕宽度.

|前缀|含义|对应的像素 min-width|适用设备|
| ----| -----------| --------------------| -----------------|
|`<无>`|默认|0~639px|手机竖屏|
|`sm`|Small|640px|大屏手机/平板竖屏|
|`md`|Medium|768px|平板横屏/小笔记本|
|`lg`|Large|1024px|桌面显示器|
|`xl`|Extra Large|1280px|大桌面显示器|
|`2xl`|2XL|1536px|超大屏幕|

### 案例 1 - 方块变色

可以使用这个东西, 进行多设备大小的检测:

```tsx
const ResponsiveBox = () => {
  return (
    <div className="p-10">
      <div
        className="
        w-full h-32 rounded-xl flex items-center justify-center text-white font-bold text-2xl shadow-lg
        transition-colors duration-500

        bg-red-500
        sm:bg-orange-500
        md:bg-yellow-500
        lg:bg-green-500
        xl:bg-blue-500
      "
      >
        {/* 这里用文字提示当前的颜色逻辑 */}
        <span className="block sm:hidden">我是手机 (Red)</span>
        <span className="hidden sm:block md:hidden">我是小平板 (Orange)</span>
        <span className="hidden md:block lg:hidden">我是平板 (Yellow)</span>
        <span className="hidden lg:block xl:hidden">我是电脑 (Green)</span>
        <span className="hidden xl:block">我是大屏 (Blue)</span>
      </div>
    </div>
  );
};

export default ResponsiveBox;
```

![2602101620](../../../../_attachments/2602101620-20260213182738-caf4ln2.gif)

### 案例 2 - 响应式宫格布局

这才是我们实际开发中用的.

```tsx
const ProductGrid = () => {
  // 生成 6 个假数据
  const products = [1, 2, 3, 4, 5, 6];

  return (
    <div className="p-8 bg-gray-50 min-h-screen">
      <h2 className="text-2xl font-bold mb-6 text-gray-800">热门商品</h2>

      {/* 核心布局代码：
        1. grid: 开启网格
        2. gap-6: 卡片之间的间距 24px
        3. grid-cols-1: 默认（手机）一行 1 列
        4. sm:grid-cols-2: 屏幕 > 640px 时，一行 2 列
        5. lg:grid-cols-3: 屏幕 > 1024px 时，一行 3 列
        6. xl:grid-cols-4: 屏幕 > 1280px 时，一行 4 列
      */}
      <div className="grid gap-6 grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4">
        {products.map((item) => (
          <div
            key={item}
            className="bg-white rounded-xl shadow-sm hover:shadow-md transition p-4 border border-gray-100"
          >
            {/* 图片占位 */}
            <div className="h-40 bg-blue-100 rounded-lg mb-4 flex items-center justify-center text-4xl">
              📦
            </div>

            <h3 className="font-bold text-lg">商品名称 {item}</h3>
            <p className="text-gray-500 text-sm mb-4">
              这是一个非常棒的商品描述...
            </p>

            <div className="flex justify-between items-center">
              <span className="text-blue-600 font-bold">$99.00</span>
              <button className="px-3 py-1 bg-blue-600 text-white text-sm rounded-lg hover:bg-blue-700">
                购买
              </button>
            </div>
          </div>
        ))}
      </div>
    </div>
  );
};

export default ProductGrid;
```

![image](../../../../_attachments/image-20260213183022-lwu7xrp.png)

至此, 我们已经学会了如何基础的使用 Tailwind CSS 了.

## 接下来怎么做

和学习 CSS 是一样的, 我们一次性不能记住所有的类名, 所以只能在不断地学习中积累.
