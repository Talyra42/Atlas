## 为什么需要 Box

刚才我们的文本都只能从上到下，一行一行的堆起来。但是真正的 TUI，显然不是这样的，真正的 TUI 是会层次分明的，展示不同的信息也不会全部堆在一个地方。

为了设置这些位置关系，我们就会使用 Box 了，Box 就是专门用来管理东西放在哪，怎么对齐，横排还是竖排的组件。

## Box 是什么

一句话理解：`<Box>` ​就是浏览器里的 `<div style="display: flex">`，可以把它想象为浏览器的每一个 div 都自带了 flex 属性。

这句话有一个关键点：Box 自带 flex 布局，我们不需要写 display 了；同时，只要我们会用浏览器的 flexbox，那么所有的 Box 的属性基本都可以直接使用了。

## 主轴和交叉轴

和浏览器是一样的，Flexbox 的一切都围绕着两个轴：

- 主轴：内容排列的方向
- 交叉轴：和主轴垂直的方向

默认来说，主轴的方向是从左到右，也就是 row，如果需要从上到下，则是 column。

### flexDirection

这个属性决定了内容堆叠的方向，默认来说，Box 的主轴是 row 方向：

```tsx
export default function App({}: Props) {
  return (
    <>
      {/* 默认 */}
      <Box flexDirection="row">
        <Text>A</Text>
        <Text>B</Text>
        <Text>C</Text>
      </Box>

      {/* 竖着 */}
      <Box flexDirection="column">
        <Text>A</Text>
        <Text>B</Text>
        <Text>C</Text>
      </Box>
    </>
  );
}
```

输出如下：

```txt
ABC
A
B
C
```

### justifyContent 和 alignItems

知道了两个轴，这两个对齐属性就是字面意思：

- justifyContent: 沿主轴如何对齐
- alignItems: 沿交叉轴如何对齐

这个部分和浏览器的是一样的，就只演示一种情况了：

```tsx
export default function App({}: Props) {
  return (
    <>
      {/* 默认 */}
      <Box flexDirection="row" justifyContent="center">
        <Text>A</Text>
        <Text>B</Text>
        <Text>C</Text>
      </Box>

      {/* 竖着 */}
      <Box flexDirection="column" alignItems="center">
        <Text>A</Text>
        <Text>B</Text>
        <Text>C</Text>
      </Box>
    </>
  );
}
```

这样做，这两个的文本，就都是水平居中的了。

## 和浏览器的差异

主要和浏览器的 Flexbox 进行如下对比：

|属性|浏览器 CSS|Ink 的 Box|
| --------------| -----------------------------| -----------------------|
|是否要写 `display: flex`|要|不用，默认就是 Flex|
|长度单位|px、em、vh 等|字符格或百分比|
|支持的布局模型|Flexbox、Grid、float、定位 等|只有 Flexbox 的一个子集|
|`alignContent` 默认值|`stretch`|`flex-start` 多行不强制拉伸|

反正就是没有定位这种东西，剩下的反正可以通过 Flex 拼出来。
