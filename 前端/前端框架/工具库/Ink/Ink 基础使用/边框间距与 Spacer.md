## 为什么需要这些

我们目前虽然有了 Box，但是少了几个装饰用的东西：

- 边框（外面的一圈线）
- 间距（边框和文本之间的留白）
- 把元素推到两端的能力

只要学会了这些东西，我们就可以画出来一个盒子了。

## 边框 borderStyle

默认情况下，Box 是没有边框的。只有当你设置了 `borderStyle` 时才会加上边框，反之亦然，常用取值：

|borderStyle|样子|
| -----------| ---------------|
|single|普通单线|
|double|双线|
|round|圆角|
|bold|加粗|
|classic|经典 ASCII 风格|

代码中这么写：

```tsx
export default function App({}: Props) {
  return (
    <>
      <Box justifyContent="center" borderStyle="single">
        <Text>普通单线</Text>
      </Box>
      <Box justifyContent="center" borderStyle="double">
        <Text>双线</Text>
      </Box>
      <Box justifyContent="center" borderStyle="round">
        <Text>圆角</Text>
      </Box>
      <Box justifyContent="center" borderStyle="bold">
        <Text>加粗</Text>
      </Box>
      <Box justifyContent="center" borderStyle="classic">
        <Text>经典 ASCII 风格</Text>
      </Box>
    </>
  );
}
```

输出如下：

![image](../../../../../_attachments/image-20260613154257-hpavc9x.png)

---

另外，可以通过 `borderColor`​ 控制边框颜色，取值和 Text 的 color 是一样的，甚至可以单独设置上下左右四条边的颜色，比如 `borderTopColor`​ 这种，以及通过 `borderTop={false}` 关掉某条边。

```tsx
export default function App({}: Props) {
  return (
    <>
      <Box
        justifyContent="center"
        borderStyle="single"
        borderBottom={false}
        borderTopColor={'green'}
      >
        <Text>普通单线</Text>
      </Box>
      <Box
        justifyContent="center"
        borderStyle="double"
        borderTop={false}
        borderBottomColor={'blue'}
      >
        <Text>双线</Text>
      </Box>
    </>
  );
}
```

这样可以组合出来有意思的样式：

![image](../../../../../_attachments/image-20260613154602-ktjk69m.png)

## padding 与 margin

边距，和 CSS 完全是一个意思，主要是注意里外。

|部分|位置|相关属性|
| -------| --------------------------| -------------|
|内容|最里层|无|
|padding|边框**内侧**，边框和内容之间的留白|`padding`​ `paddingX`​ `paddingY`​ `paddingTop/Bottom/Left/Right`|
|border|边框那一圈线本身|`borderStyle`​ `borderColor`|
|margin|边框**外侧**，和别的元素拉开距离|`margin`​ `marginX`​ `marginY`​ `marginTop/Bottom/Left/Right`|

示例代码：

```tsx
export default function App({}: Props) {
  return (
    <Box borderStyle="round" paddingX={2} paddingY={1}>
      <Text>四周有留白</Text>
    </Box>
  );
}
```

![image](../../../../../_attachments/image-20260613154938-cpgej0h.png)

反正记住 padding 是内边距，margin 是外边距就行了。

## 宽高与百分比

一定记住，单位是格数，那么对于 width 就是多少个字符，height 就是多少行了（对于有边框的来说，这个告诉和宽度都是包括边框的）。两者也可以写作百分比，按照父元素的尺寸来计算。

```tsx
export default function App({}: Props) {
  return (
    <>
      <Box borderStyle={'round'} width={20}>
        <Text>A</Text>
      </Box>
      <Box borderStyle={'round'} height={5}>
        <Text>B</Text>
      </Box>
      <Box borderStyle={'round'} width="50%">
        <Text>D</Text>
      </Box>
    </>
  );
}
```

输出如下：

![image](../../../../../_attachments/image-20260613155316-j82ko9o.png)

其他的属性也差不多，什么 maxWidth 之类的也有，但是存在一个限制：minWidth 和 maxWidth 暂时不支持百分比，只能使用数字。

## Spacer 撑开空间

其实就是弹性空间，可以在不设置布局的情况下，将两个东西顶开：

```tsx
export default function App({}: Props) {
  return (
    <Box flexDirection="column">
      <Text>加载素材中</Text>
      <Text>保存素材中</Text>
      <Text>检查素材中</Text>
      <Box>
        <Text>左边的描述</Text>
        <Spacer />
        <Text>右边的进度 99%</Text>
      </Box>
    </Box>
  );
}
```

这样就可以看到左右的分布了：

![image](../../../../../_attachments/image-20260613155646-fgn2ppk.png)

## 小结

到目前位置，我们已经可以尝试构建一个好看的用户界面了：

```tsx
export default function App() {
  return (
    <Box flexDirection="column" borderStyle="round" paddingX={1} width={42}>
      <Box justifyContent="space-between">
        <Text color="magenta">构建进度</Text>
        <Text dimColor>60%</Text>
      </Box>
      <Text>
        <Text color="green">{'█'.repeat(20)}</Text>
        <Text dimColor>{'█'.repeat(13)}</Text>
      </Text>
    </Box>
  );
}
```

输出如下，还是比较好看的：

![image](../../../../../_attachments/image-20260613155840-1fj20dm.png)

分析一下，他其实就是一个 column 方向的大盒子，里面两行，第一行左右两个文本，第二行直接展示多个涂上的框框，然后通过 dimColor 来实现浅色的样式。
