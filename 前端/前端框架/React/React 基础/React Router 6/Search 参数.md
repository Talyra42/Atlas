## 基本结构

这里删掉之前的参数, 我们换一种形式. 查询参数就是类似于 `?name=xxx` 这种的格式, 所以我们基于刚才的进行改变:

```jsx
<li key={messageObj.id}>
    <Link
        to={`detail?id=${messageObj.id}&title=${messageObj.title}&content=${messageObj.content}`}>
        {messageObj.title}
    </Link>&nbsp;&nbsp;
</li>
```

## 获取参数

那么对应的, 其实使用的钩子大差不差, 就是 `useSearchParams`, 相比之前的就简单太多了. 那么使用的时候, 还是和刚才的一样吗? 然而并不是的. 不妨获取看看情况:

```jsx
const a = useSearchParams()
console.log(a)
```

![|450](../../../../../_attachments/Pasted%20image%2020250516224736-20260208235616-ilmfrpc.png)

获取到的居然是一个数组! 这里我们需要按照解构一个数组的形式来获取需要的东西. 分别是 search 和 setSearch. 另外, 这里的 search 并不能直接使用, 而是需要使用 `.get` 方法来获取需要的内容. 例如下面, 就实现了获取对应的查询参数:

```jsx
import React from 'react';
import {useSearchParams} from "react-router-dom";

const Detail = () => {
    const [search, setSearch] = useSearchParams();
    return (
        <ul>
            <li>{search.get('id')}</li>
            <li>{search.get('title')}</li>
            <li>{search.get("content")}</li>
        </ul>
    );
};

export default Detail;
```

效果完全正常的显示了.

## 更新参数

setSearch 函数, 主要是用来更新传入的 search 参数用的. 比如我写一个按钮, 更新对应的查询参数, 就可以按照下面这样的写法:

```jsx
<button onClick={()=>setSearch('id=000&title=kaede&content=yyt')}>
点我更新search参数
</button>
```

就可以实现更新当前的 search 参数啦~

![|241](../../../../../_attachments/GIF%202025-5-16%2022-53-13-20260208235616-13w1uad.gif)
