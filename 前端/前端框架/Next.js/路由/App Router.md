## page

Next.js 的最重要的概念, Next.js 帮助我们实现了文件系统路由.

文件所在的地址, 会映射到网络请求当中, 就像官方文档中的一个图:

![image](../../../../_attachments/image-20260218182015-shd9f9y.png)

这个 app 会直接映射到访问的根路径, 里面的各种文件夹, 都会进一步的根据文件夹名称进行映射.

例如这里创建一个 `blog/page.tsx`.

![image](../../../../_attachments/image-20260218182604-r8nv6nt.png)

这个时候访问 `/blog` 就可以看到这个文本了:

![image](../../../../_attachments/image-20260218182631-bynepoc.png)

每个这个目录中, `page.tsx` 就决定了展示的内容.

这里的 `layout.tsx` 会自动的对内部的文件进行嵌套, 网页上面也是一样的, 自动进行嵌套 (children).

## layout 与 template

对应目录下的 `layout.tsx`​ 和 `template.tsx`, 布局是多个页面共享的 UI, 例如导航栏、侧边栏、底部.

而模板的基本作用和布局是一样的, 不过不会储存里面的状态.

就是如果在布局里面有 useState 这种状态, 那么就算切换页面了, 只要布局还在, 就不会清空状态; 但是如果用的是模板, 那么每次切换页面, 里面的数据都会被直接清空.

如果两者同时存在, 渲染顺序为: layout → template → page

## loading

对应目录下的 `loading.tsx`, 用来实现加载中的等待效果, 例如:

```tsx
const Loading = () => {
  return <div>Loading NOW</div>;
};

export default Loading;
```

 然后对应的 page 里面, 增加一些耗时工作:

```tsx
const Index = async () => {
  // 模拟一个加载效果
  await new Promise((res) => setTimeout(() => res("Good"), 1000));
  return (
    <div>
      <h1>Hello World</h1>
    </div>
  );
};

export default Index;
```

现在刷新, 就可以看到这个 Loading 了.

![2602101620](../../../../_attachments/2602101620-20260218193133-saw9i55.gif)

## error

同理, 也是一种特殊的页面. 只要页面里面出现了报错, 就会自动的重定向到 `error.tsx`.

但是注意, error 错误必须是一个客户端组件, 服务端不行.

```tsx
"use client";

const ErrorPage = () => (
  <div className="font-bold text-red-600 text-2xl">Some thing Error!</div>
);

export default ErrorPage;
```

然后在 page 里面抛出一个错误:

```tsx
const Index = async () => {
  // 模拟一个加载效果
  await new Promise((_, rej) => setTimeout(() => rej("Good"), 1000));
  return (
    <div>
      <h1>Hello World</h1>
    </div>
  );
};

export default Index;
```

这个时候, 就可以看到错误了. 底部的调试工具也会有提示信息:

![2602101620](../../../../_attachments/2602101620-20260218193521-b3r195u.gif)

## not-found

虽然 Next.js 会生成默认的 404 页面, 但是我们也可以进行自定义, 只需要在 app 目录下, 创建一个 `not-found.tsx` 即可.

```tsx
const Index = () => {
  return (
    <div>
      <div className="font-bold text-7xl">404 Not There!</div>
    </div>
  );
};

export default Index;
```

只要访问了任何的 404 页面, 都会重定向到这里.

![image](../../../../_attachments/image-20260218193724-yskbsph.png)
