## 需求

我们可以给目前的项目一个侧边栏，允许用户实现多对话管理、设置 AI 名称、性格的功能。

## 实现

首先修改一下目前的系统提示词，之前的提示词太过于单一了：

```py
# 系统提示词
system_prompt = """
你叫小鲸鱼，现在是用户的助手，请完全代入助手的角色。
规则：
1. 每次只回一条消息
2. 匹配用户的语言
3. 回复简短，像微信聊天一样
4. 回复的内容要充分体现性格特征
伴侣性格：
- 活泼开朗
你必须要严格遵守上述规则来回复用户。
"""
```

无论如何，目前其实是一个固定的提示词，我们希望用户可以自定义这个部分。

所以我们先实现左侧侧边栏吧，其实就是使用 Streamlit 的对应组件，随后进行使用：

```py
# 左侧侧边栏
with st.sidebar:
    # 添加里面的元素
    st.subheader("AI 设置")
```

现在就可以看到左边侧边栏已经出现了：

![image](../../../../../_attachments/image-20261204120637-tqvjact.png)

接下来就是进一步完善，增加更多的配置项之类的东西：

```py
import os

import streamlit as st
from openai import OpenAI

# AI 交互客户端
client = OpenAI(
    api_key=os.environ.get("DEEPSEEK_API_KEY"),
    base_url="https://api.deepseek.com",
)

# 装饰部分
st.header("AI 助手")
st.logo("./assets/001-test.svg")

# 信息缓存
if "messages" not in st.session_state:
    st.session_state.messages = []
if "nick_name" not in st.session_state:
    st.session_state.nick_name = "小鲸鱼"
if "character" not in st.session_state:
    st.session_state.character = """- 活泼开朗
"""


# 左侧侧边栏
with st.sidebar:
    st.subheader("AI 设置")
    nick_name = st.text_input("昵称", value=st.session_state.nick_name)
    if nick_name:
        st.session_state.nick_name = nick_name
    character = st.text_area("性格", value=st.session_state.character)
    if character:
        st.session_state.character = character

# 系统提示词
system_prompt = """
你叫%s，现在是用户的助手，请完全代入助手的角色。
规则：
1. 每次只回一条消息
2. 匹配用户的语言
3. 回复简短，像微信聊天一样
4. 回复的内容要充分体现性格特征
伴侣性格：
%s
你必须要严格遵守上述规则来回复用户。
"""

# 同时需要渲染出来所有的消息记录
for message in st.session_state.messages:
    st.chat_message(message["role"]).write(message["content"])

# 聊天部分
prompt = st.chat_input("请输入你的问题…")
if prompt:
    st.chat_message("user").write(prompt)
    # 存储用户的消息
    st.session_state.messages.append(
        {
            "role": "user",
            "content": prompt,
        }
    )

    # 调用大模型
    response = client.chat.completions.create(
        model="deepseek-flash",
        messages=[
            {
                "role": "system",
                "content": system_prompt
                % (st.session_state.nick_name, st.session_state.character),
            },
            *st.session_state.messages,
        ],
        stream=True,
    )

    # 流式输出
    # 先创建一个空的容器进行占位 后面只需要更新容器就好
    response_message = st.empty()

    full_response = ""
    for chunk in response:
        if chunk.choices[0].delta.content is not None:
            content = chunk.choices[0].delta.content
            # 拼接结果
            full_response += content
            # 渲染
            response_message.chat_message("assistant").write(full_response)

    # 储存大模型返回的结果
    st.session_state.messages.append(
        {
            "role": "assistant",
            "content": full_response,
        }
    )
```

这里需要注意：

- 昵称和性格都是需要缓存的
- 可以通过 value 设置输入框的默认值
- 系统提示词可以通过 ​`%s` ​实现模板字符串

尝试运行，测试效果：

![image](../../../../../_attachments/image-20261204121845-kgdjxjp.png)

这样就实现了自定义 AI 的昵称和性格了。
