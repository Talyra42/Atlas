还是那句话, TS 无法直接运行, 需要编译为 JS 再运行.

这里有两种编译方法, 第一种是命令行, 可以使用 npx 快捷运行:

```bash
npx tsc test.ts
```

如果没有报错, 就可以看到多了一个 JS 文件了:

![image](../../../../_attachments/image-20260224200703-l6wwdmt.png)

现在我们就可以直接运行这个 JS 文件了, 比如 `node test.js`.

---

不过这个太麻烦了, 没改一次都需要重写编译, 我们更喜欢自动化编译.

对于一个空目录, 初始化一下当前目录.

```bash
pnpm init
npx tsc --init .
```

随后, 会出现一个 `tsconfig.json` 文件:

![image](../../../../_attachments/image-20260224201201-78r6fgm.png)

这里有一堆的配置项, 不需要记住, 遇到了以后再了解一下即可.

随后, 我们就可以监听当前项目文件的修改, 然后实时生成对应的 JS 文件了.

```bash
npx tsc --watch
```

启动以后, 可以看到多了一堆的文件:

![image](../../../../_attachments/image-20260224201423-nw4y83a.png)

这里的 `index.js` 就是生成的 js 文件了.

---

正常开发工作中, 我们不会这么做, 一般这种 TS 的编译工作都是脚手架帮我们做的, 比如 Vite 这种.
