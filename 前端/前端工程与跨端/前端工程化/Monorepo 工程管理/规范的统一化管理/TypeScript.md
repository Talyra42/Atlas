## 统一配置

一般来说，大型项目都会用到 TS；而 TS 既然大家都用到了，那么配置之类的也肯定都是一致的了；所以 TS 也需要加入统一管理中。

所以我们在项目根目录中安装 TS：

```bash
pnpm -Dw add typescript @types/node
```

随后进行配置，创建 ​`tsconfig.json` 文件，比如：

```json
{
  "compilerOptions": {
    "baseUrl": ".",
    "module": "esnext",
    "target": "esnext",
    "types": [],
    "lib": ["esnext"],
    "sourceMap": true,
    "declaration": true,
    "declarationMap": true,
    "noUncheckedIndexedAccess": true,
    "exactOptionalPropertyTypes": true,
    "strict": true,
    "verbatimModuleSyntax": false,
    "moduleResolution": "bundler",
    "isolatedModules": true,
    "noUncheckedSideEffectImports": true,
    "moduleDetection": "force",
    "skipLibCheck": true
  },
  "exclude": ["node_modules"]
}
```

这样所有的 TS 代码就都跟随这个统一的配置来进行编译了。

## 单独配置

如果这个时候查看 backend 的代码，会发现直接报错了：

![image](../../../../../_attachments/image-20261005133234-vb320xq.png)

这是因为我们没有配置后端需要的类型；这里就需要进行单独的 TS 配置，我们可以在后端代码创建一个 tsconfig 文件，进行覆盖：

```json
{
  "extends": "../../tsconfig.json",
  "compilerOptions": {
    "types": ["node"],
    "lib": ["ESNext"],
    "ignoreDeprecations":"6.0"
  },
  "include": ["src"]
}
```

重启 TS 环境，就发现已经不会报错了。

---

对于前端，我们也可以复制一份过去，然后前端不需要 Node，但是需要 DOM，就可以直接修改这里的 types：

```json
{
  "extends": "../../tsconfig.json",
  "compilerOptions": {
    "types": [],
    "lib": ["ESNext", "DOM"],
    "ignoreDeprecations":"6.0"
  },
  "include": ["src"]
}
```

这样就实现了不同环境的区分了。
