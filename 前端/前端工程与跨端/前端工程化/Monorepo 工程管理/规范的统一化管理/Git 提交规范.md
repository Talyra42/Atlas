## 初始化仓库

既然用到了 git，自然需要先初始化当前的仓库了。这里记得创建 ​`.gitignore`​ 文件，然后直接 ​`git init` 即可。

```txt
# Logs
logs
*.log
npm-debug.log*
yarn-debug.log*
yarn-error.log*
lerna-debug.log*
pnpm-debug.log*
# Diagnostic reports
report.[0-9]*.[0-9]*.[0-9]*.[0-9]*.json
# Runtime data
pids
*.pid
*.seed
*.pid.lock
# Coverage directories
coverage
*.lcov
nyc_output
# Dependency directories
node_modules/
jspm_packages/
bower_components/
web_modules/
# Cache files
npm
eslintcache
stylelintcache
rpt2_cache/
rts2_cache_cjs/
rts2_cache_es/
rts2_cache_umd/
# Environment variables
env
env.development.local
env.test.local
env.production.local
env.local
# Build output
next
out
nuxt
dist
cache/
parcel-cache
vuepress/dist
temp
docusaurus
serverless/
fusebox/
dynamodb/
# IDE and editor files
vscode/
idea/
*.sublime-project
*.sublime-workspace
# Miscellaneous
DS_Store
Thumbs.db
```

## commitizen

首先安装：

```bash
pnpm -Dw add @commitlint/cli @commitlint/config-conventional commitizen cz-git
```

其中：

- `@commitlint/cli` ​是工具的核心
- `@commitlint/config-conventional` ​是基于 conventional commits 规范的配置文件
- `commitizen` ​提供了一个交互式编写 commit 信息的插件
- `cz-git` ​是国人开发的一款工具，工程性更强，自定义更高，交互性更好

随后配置一下 pnpm 命令，方便我们运行：

```json
"scripts": {
  "commit": "git-cz"
},
"config": {
  "commitizen": {
    "path": "node_modules/cz-git"
  }
},
```

现在我们提交的时候，直接 ​`pnpm commit` 就可以提交了。

另外，也需要创建一个配置文件 ​`commitlint.config.js`​，具体配置可以参考 [Commitlint Configuration](https://commitlint.js.org/reference/configuration.html)。

随后尝试运行这个命令，就可以看到交互式的提交了：

![image](../../../../../_attachments/image-20261006113832-jqjdrmw.png)

交互式的提交，提交的内容就是工程化的、标准化的了。

## husky

Husky 是用来连接 Git Hook 的，就是提交之前做一些事情，提交之后做一些事情。我们可以通过 Husky 定义提交之前做一些验证，验证不通过直接不允许提交。

首先安装 Husky：

```bash
pnpm -Dw add husky
```

随后进行初始化：

```bash
pnpx husky init
```

查看项目，发现多了一个 ​`.husky`​ 目录，其中有 ​`pre-commit` 文件：

![image](../../../../../_attachments/image-20261006114246-xd46xa1.png)

这个 ​`pre-commit` 就是我们的校验文件了，直接往里面写入需要在提交前验证的命令即可，比如：

```bash
pnpm lint:prettier && pnpm lint:eslint
```

这个时候再次提交，如果有代码不规范存在问题，校验没有通过，就会出现报错了：

![image](../../../../../_attachments/image-20261006114505-a9kimvh.png)

> [!tip]
> 这里甚至可以运行自定义脚本，任何脚本都是可以的。

## lint-staged

一般来说，项目中 husky 是和 lint-staged 配合使用的；不过对于小项目来说，倒是也没有必要一起用。

首先进行安装：

```bash
pnpm -Dw add lint-staged
```

随后配置一下命令：

```json
"precommit": "lint-staged"
```

以及对应的配置文件 ​`.lintstagedrc.js`：

```js
export default {
  "*.{js,ts,mjs,cjs,json,tsx,css,less,scss,vue,html,md}": ["cspell lint"],
  "*.{js,ts,vue,md}": ["prettier --write", "eslint"]
};
```

他是用来检查暂存区的文件的，可以通过这个工具来根据配置检查文件，大概就是，某个文件后缀，用什么检查，进而实现更加精细化的配置。
