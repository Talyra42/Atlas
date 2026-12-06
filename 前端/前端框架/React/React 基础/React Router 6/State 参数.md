## 传递参数

state 参数和 search 参数都是一样不需要占位的, 所以代码不需要改动太多. 但是传参的时候, 传递的时候, to 还是正常写, 加上一个 state 属性即可.

```jsx
<Link to='detail' state={{
    pathname: 'detail',
    state: {
        id: messageObj.id,
        title: messageObj.title,
        content: messageObj.content
    }
}}>{messageObj.title}
</Link>
```

## 接收参数

这次接收的是 state 参数, 但是 useState 有自己的作用, 所以我们不能这么写. 这里我们需要用到的是 `useLocation`. 直接从 useLocation 中的 state 进行解构即可得到需要的属性:

```jsx
import React from 'react';
import {useLocation} from "react-router-dom";

const Detail = () => {
    // 获取state参数
    const {id, title, content} = useLocation().state.state
    return (
        <>
            <ul>
                <li>{id}</li>
                <li>{title}</li>
                <li>{content}</li>
            </ul>
        </>
    );
};

export default Detail;
```

> 这里存在未知的问题, 不过还是可以获取到值的.
