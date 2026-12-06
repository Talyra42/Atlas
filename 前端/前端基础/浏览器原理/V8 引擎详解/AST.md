## AST 的概念

### 什么是 AST

我们都知道，V8 会先将 JS 代码转换为 AST，但是实际上所有的语言，都会将源代码转换为 AST，也就是抽象语法树。

它并不是 V8 特有的东西，更不是 JS 特有的。

运行 JS 程序，需要处理原始 JS 文件才能让 V8 理解，而第一步就是将 JS 转换为 AST，本质上就是一个标识程序结构的对象，然后再由 Ignition 编译 AST 生成字节码。

### AST 的用途

AST 的作用不仅仅是用在 V8 的编译上，实际的开发其实也很常用，比如 babel 插件将 ES6 编译为 ES5、TS 编译为 JS、代码压缩、CSS 预处理器、ESLint 等等。

他们的底层原理其实都是 AST。

### 结构

我们已经知道了 AST 是一个什么样的东西，那么它的结构是什么呢？

这里有一个在线小工具，可以直接将 JS 转化为 AST 树：[ESPrima](https://esprima.org/demo/parse.html#)

![image](../../../../_attachments/image-20260307102455-jm5mu5f.png)

这里的解析格式是符合业界规范的：最早由 JS 之父 Brendan Eich 设计了第一代 JS 引擎 SpiderMonkey，后来交给了 Mozilla 维护，最后开源成为了 Parser_API，逐步伴随着 ECMAScript 的升级迭代，慢慢的成为了现在的业界规范。

这个格式并不复杂，其实就是一些类的嵌套。

## AST 编译过程

### 基本流程

首先过一下流程图：

![image](../../../../_attachments/image-20260307101209-lgoqy7u.png)

标准的 AST 工具和 V8 生成的 AST 流程稍有不同，原因是需求不同。

常用的 Babel 将 ES6 转化为 ES5 的时候，需要保留原有结构并进行全量的解析，最后生成新的代码；而 V8 生成的 AST 不需要这个转换过程，所以生成的时候就有了优化空间。

当然，Scanner 和 Parser 是都需要进行的。

### 词法分析

Scanner 最重要的功能就是将 JS 源码转换为一个个有意义的词（token）形成的数组，比如一个最简单的代码：

```js
var a = 123;
```

可以这样进行推演：

- 通过条件判断输入的字符是字母、`/`​、数字、空格、`(`​、`)`​、`;` 等等
- 如果是 `;`​ 则生成 `{"type": "Punctuator","value": ";"}` 放入数组中
- 如果是字母，则继续看是否还是字母或者数字，直到不是字母或者数字位置；并且如果发现这个字符串是一个 var 或者其他的 keyword，并且下一个字符是空格，则生成 `{"type": "Keyword", "value": "var"}` 进入数组中
- 继续向后找，找到了 `a`​，并且上一个字符串时 var，则生成 `{"type": "Identifier", "value": "a"}` 放入数组
- 发现了一个 `=`​，则生成 `{"type": "Punctuator", "value": "="}` 放入数组
- 发现了 `123`​，是个数字，继续放入数组 `{"type": "Numeric", "value": "123"}`
- 最后，发现了 `;`​，生成 `{"type": "Punctuator", "value": ";"}` 放入数组

在工具中如下：

![image](../../../../_attachments/image-20260307102027-3k0ntul.png)

大致的原理就是这样，不过 V8 有自己的实现策略，不会这么简单；但是基础的原理都是类似的。

V8 的实现策略可以直接看看官网的说法：[v8.dev/blog/scanner](https://v8.dev/blog/scanner)

### 语法分析

接下来就是 Parser 做的工作了，对词法分析后的结果再次进行分析，分析过程就是将该数组转换为一个对象，原理就是遍历数组，判断，生成 AST。

普通的 AST 树是使用同一个业界标准的，也就是通过 Parser 生成的 AST 树可以直接给 Babel 进行编译转换，但是通过 V8 生成的则需要用 V8 自己的 Ignition 引擎生成，因为要进行结果优化。

还是说最简单的：

```js
var a = 123;
```

这里 V8 的生成结果对比如下：

![image](../../../../_attachments/image-20260307102705-nmm1i1s.png)

但如果把 123 换成一个运算，事情就不太一样了：

![image](../../../../_attachments/image-20260307102740-mivf8go.png)

V8 直接进行了计算，这是为了减少后面通过 Lignition 生成字节码所需要小号的资源，从而提升性能。

甚至，对于一个函数来说：

```js
function test(){
	return 1 + 2;
}
```

![image](../../../../_attachments/image-20260307102841-jiiua2j.png)

压根没有管这个函数里面的东西，因为 V8 发现它压根没有被调用。

显而易见，V8 会帮助我们做很多的事情，具体可以参考 [官方文档](https://v8.dev/blog/preparser)。
