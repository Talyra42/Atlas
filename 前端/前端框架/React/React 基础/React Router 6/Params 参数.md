## 基本结构

这里先改一下数据结构, 我希望我的列表是动态进行渲染的, 就使用一个 useState 即可

```jsx
import React, {useState} from 'react';

const Message = () => {
    // 定义可改变的数据
    const [messages] = useState([
        {id: '001', title: '消息1', content: 'yyt最可爱啦'},
        {id: '002', title: "消息2", content: "lc也很可爱"},
        {id: '003', title: "消息3", content: "yyt和lc要一直一起"},
        {id: '004', title: "消息4", content: "lc也要!"},
    ]);

    return (
        <div>
            <ul>
                {
                    messages.map((messageObj) => {
                        return (
                            <li key={messageObj.id}>
                                <a href="/message1">{messageObj.title}</a>&nbsp;&nbsp;
                            </li>
                        )
                    })
                }
            </ul>
        </div>
    );
};

export default Message;
```

接下来写一个 Detail 组件, 用来接收传入的一些参数. 另外考虑到这个 Detail 是 Message 的子路由, 所以再次写一个 children 出来.

```jsx
{
    path: 'message',
    element: <Message/>,
    children: [
        {
            path: 'detail',
            element: <Detail/>
        }
    ]
}
```

接下来修改一下上面配置的 a 标签为一个 Link 标签, 并且 to 指向我们配置好的路由:

```jsx
messages.map((messageObj) => {
    return (
        <li key={messageObj.id}>
            <Link to={'detail'}>{messageObj.title}</Link>&nbsp;&nbsp;
        </li>
    )
})
```

最后, 引入 `Outlet`, 进而将子路由的组件放入页面当中:

```jsx
<hr/>
{/*定义一个用来展示子路由组件的地方*/}
<Outlet/>
```

## 传递参数

之前我们学习过的, 这种路由有三种参数的传递形式: params, search 和 location.state. 在这里就有一些不太一样了, 首先携带参数还是一样的, 直接模板字符串即可:

```jsx
<li key={messageObj.id}>
    <Link
        to={`detail/${messageObj.id}/${messageObj.title}/${messageObj.content}`}
    >
        {messageObj.title}
    </Link>&nbsp;&nbsp;
</li>
```

但是对应的路由字符串也需要有所变化. 回到路由定义的地方, 修改一下路由:

```jsx
{
    path: 'message',
    element: <Message/>,
    children: [
        {
            path: 'detail/:id/:title/:content',
            element: <Detail/>
        }
    ]
}
```

这样就可以获取了, 不妨看一看.

![|425](../../../../../_attachments/GIF%202025-5-16%2021-57-18-20260208235616-6rlf2id.gif)

## 接收参数

之前我们可以通过 this 来获取数据, 但是现在是函数式组件, 所以只能借助 hooks 了. 这个 hook 叫做 `useParams`, 非常的直白, 使用起来也非常的简单:

```jsx
import React from 'react';
import {useParams} from "react-router-dom";

const Detail = () => {
    // 接收参数
    const {id, title, content} = useParams()
    return (
        <ul>
            <li>{id}</li>
            <li>{title}</li>
            <li>{content}</li>
        </ul>
    );
};

export default Detail;
```

现在直接就能够看到正常的效果了!

![|275](../../../../../_attachments/GIF%202025-5-16%2021-59-43-20260208235616-mkl5yqu.gif)
