## 引言

我们可以了解一下更多的功能，更多的常用组件。

这里直接上代码和对应的样式，方便进行回顾：

## 常用组件

### 标题

在前面的入门程序部分已经使用过了，这里就不再进行赘述。

### 段落文字

有点类似于 AI 输出的内容，大概就是一段一段的内容：

```py
import streamlit as st

st.write(
    "阿青的家在河边，夜晚的水面总是映着一轮静静的月。那天，他在岸边发现一只小木船，船身有些旧，却散发着淡淡的松木香。"
)
st.write(
    "他推船入水，坐了进去。船轻轻摇晃，像在呼吸。阿青划着桨，河水在月光下闪着银色的光，仿佛他正驶向一个梦。"
)
st.write(
    "河面很安静，只有水声和偶尔的虫鸣。阿青忽然看到前方有一团微光漂浮着，像一颗小星星。他靠近，发现那是一盏纸灯，灯里有一张折得很整齐的纸。"
)
st.write("纸上写着：“愿你找到属于自己的方向。”字迹温柔而坚定。")
```

![image](../../../../_attachments/image-20261204094748-ev1uvoq.png)

可以看到，段落前后都有一定的间距。

### 图片

 首先准备一些本地图片文件，随后编写代码：

```py
import streamlit as st

st.image("./assets/sample-photo-1920x1080.webp")
```

![image](../../../../_attachments/image-20261204095113-dw4coey.png)

### 音频

和图片是一样的，就是方法不一样而已：

```py
import streamlit as st

st.audio("./assets/sample-3s-8khz.wav")
```

![image](../../../../_attachments/image-20261204095245-x0cura5.png)

### 视频

同理：

```py
import streamlit as st

st.video("./assets/sample-10s.mp4")
```

![image](../../../../_attachments/image-20261204095553-kxdorfv.png)

### Logo

这个是网站左上角的一个图片，相当于网站的 Logo，使用方式和图片是一样的：

```py
import streamlit as st

st.video("./assets/sample-10s.mp4")
st.logo("./assets/001-test.svg")
```

![image](../../../../_attachments/image-20261204100058-dlgiq2s.png)

### 表格

表格的数据可以是一个 DataFrame，也可以是一个普通的字典，比如：

```py
import streamlit as st

student_data = {
    "Name": ["A", "B", "C"],
    "Age": [11, 12, 13],
    "Score": [100, 120, 130],
}

st.table(student_data)
```

这里的 Key 就是表头，后面的数组就是从上到下的数据了：

![image](../../../../_attachments/image-20261204100404-zz41jme.png)

### 输入框

我们可以采集用户输入的信息进而进行一些计算：

```py
import streamlit as st

# 定义输入框，可以通过返回值拿到用户输入的信息
user_name = st.text_input("请输入姓名")

# 直接渲染出来
st.write(f"你的姓名为：{user_name}")
```

![image](../../../../_attachments/image-20261204100610-u0ztdqd.png)

这里的输入过程中是不会进行展示的，只有输入结束，焦点离开或者回车以后，才会进行提交。

输入框也可以指定类型，比如说密码类型：

```py
import streamlit as st

# 定义输入框，可以通过返回值拿到用户输入的信息
user_name = st.text_input("请输入姓名")
user_pass = st.text_input("请输入密码", type="password")

# 直接渲染出来
st.write(f"你的姓名为：{user_name}\n你的密码为：{user_pass}")
```

![image](../../../../_attachments/image-20261204100742-l7bph1k.png)

### 单选按钮

类似输入框，可以设置默认选择：

```py
import streamlit as st

# 可以通过返回值接受
gender = st.radio(
    "Choose your gender.",
    ["Man", "Women", "Unknown"],
    # 可以通过 index 设置默认选择
    index=2,
)
st.write(f"Your gender is {gender}")
```

![image](../../../../_attachments/image-20261204101057-rm3ck1j.png)

## 结语

无论如何建议阅读官方文档，以官方文档为准。
