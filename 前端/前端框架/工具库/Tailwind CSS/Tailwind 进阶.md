## 自定义规则

Tailwind 本质上就是一套预设的字典, 但是实际开发中, 我们需要的参数可能需要一堆的东西组成, 或者是一些非标准的颜色, 间距.

在 Tailwind CSS V4 以前, 我们需要修改 `tailwind.config.js`, 但是在 v4 中, 我们可以直接使用原生 CSS 变量来拓展字典.

我们通常会使用 `@theme` 指令, 可以在全局 css 中写, 类似于如下语法:

```css
@import "tailwindcss";

/* 自定义 */
@theme {
  /* 通用语法: --类型--名称: 值; */

  /* 可以扩展颜色, 后续使用类似于 text-brand bg-brand */
  --color-brand: #646cff;

  /* 也可以拓展字体大小, 可以使用 text-tiny */
  --text-tiny: 12px;

  /* 拓展间距, 后续使用 p-123 */
  --spacing-123: 30rem;
}
```

然后, 就可以在代码中进行使用了.

![image](../../../../_attachments/image-20260216140752-pf1fr5n.png)

## 自定义类

简单说, 就是我们需要使用 Tailwind CSS, 但是我们也要自己写一些 CSS 出来.

这里可以使用 apply 直接引用原子类的样式.

```css
/* 自定义类 */
.my-custom-button {
  @apply bg-blue-500 text-white font-bold py-2 px-4 rounded;

  /* 可以正常写css样式 */
  display: inline-flex;
}
```

这样也是有代码提示的.

![image](../../../../_attachments/image-20260216141254-6b2vl5v.png)

无论如何, 需要记住:

- 能用 React 组件进行封装的, 就不要使用 `@apply`.
- 控制不了 HTML 结构的, 比如第三方库和滚动条, 才用 `@apply`.
