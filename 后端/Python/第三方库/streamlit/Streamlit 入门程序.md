如果需要使用 Streamlit，大概分为四个步骤：

1. 安装 streamlit
2. 在 python 文件中引入 streamlit 模块
3. 基于 streamlit 提供的 API 来构建 Web 应用
4. 运行程序

首先安装这个依赖：

```bash
pip install streamlit
```

对于构建页面可以查看官网的 Develop 板块，查看不同的 API：

![image](../../../../_attachments/image-20261204093727-sfckgg1.png)

随后编写代码：

```py
import streamlit as st

# 大标题
st.title("Streamlit 入门演示")

# 子标题
st.header("Streamlit 一级标题")
st.subheader("Streamlit 二级标题")
```

然后在控制台中，通过命令启动：

```py
streamlit run main.py
```

启动后会在浏览器打开一个页面，看到我们制作的 Web 页面：

![image](../../../../_attachments/image-20261204093947-rboac4p.png)

这里启动的地址为 ​`localhost:8501`​，默认使用的不是 ​`127.0.0.1` ​且默认端口为 ​`8501`，可以简单记忆一下。

此外，可以通过右上角的功能菜单修改页面样式：

![image](../../../../_attachments/image-20261204094124-kk9lw8w.png)

这就是 Stream 使用的一个完整闭环了。
