## 目录结构

首先创建一个文件夹，作为我们的工程根目录：

```shell
mkdir monorepo-study
```

对于各种子包，本质上没有规定，但是有一种习惯：

- 业务代码放入 apps 目录
  - backend
  - frontend
    - web
    - mobile
- 公共、基建代码放入 packages 目录
  - cli
  - utils
  - components
- 文档（站点）放入 docs 目录

总体就是大概这样子了，没有固定的规定，只是我们的一种习惯。

## 配置文件

对于一个 pnpm monorepo 来说，都需要一个配置文件：​`pnpm-workspace.yaml`。

其中根据自己的目录结构，写入如下内容：

```yaml
packages:
  - 'packages/*'
  - 'apps/*'
```

相当于告诉 pnpm 哪些地方是我们的子包，这里相当于告诉 pnpm packages 和 apps 中是我们的子包。

## 初始化工程

随后，我们就可以通过 pnpm 来初始化我们的项目了，这里通过 ​`--workspace-root` 在根工程目录内执行命令：

```bash
PS D:\Projects\Talyra42\monorepo-study> pnpm --workspace-root init
Wrote to D:\Projects\Talyra42\monorepo-study\package.json

{
  "name": "monorepo-study",
  "version": "1.0.0",
  "description": "",
  "main": "index.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "keywords": [],
  "author": "",
  "license": "ISC",
  "devEngines": {
    "packageManager": {
      "name": "pnpm",
      "version": "^11.17.0",
      "onFail": "download"
    }
  },
  "type": "module"
}
```

这样就初始化了根项目了；当然，进入别的目录执行也是会在项目根目录执行的。

> 这里就是通过 pnpm-workspace.yaml 来确认哪个是工程根目录的。

## 初始化子包

这里进入子文件夹，创建一个子包，然后同样初始化，并且配置子包的名称为命名空间格式：

![image](../../../../_attachments/image-20261005130903-w3rwt67.png)

随后创建一个 ​`backend/src/index.ts`，写入如下内容：

```typescript
console.log("Hello!")
```

然后也创建其他几个用于测试的包，内容复制过去即可（记得修改 package.json 中的包名）

![image](../../../../_attachments/image-20261005131152-uini8hu.png)

至此，一个 Monorepo 项目的结构就搭建好了。
