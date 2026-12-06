这两个在我们眼中, 其实就是一个的访问会在路径前面加上一个 `#`, 一个啥都没有而已. 但是其实两个东西的原理是不一样的!

BrowserRouter 使用的是 H5 的 history API, 不兼容 IE 9 以下的版本; 但是 HashRouter 使用的是 URL 的哈希值. 另外, HashRouter 中, state 一旦刷新就没了, 但是 BrowserRouter 的还会存在.

> [!note]
> HashRouter 可以用来解决一些路径错误相关的问题
