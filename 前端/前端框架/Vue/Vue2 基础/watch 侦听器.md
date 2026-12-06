## 侦听器介绍

watch 就是一个用来监视数据变化的东西. 只要数据发生了变化, 就会执行一些业务逻辑, 或者异步操作. 基本语法很简单, 对于简单的数据类型可以直接进行监视; 对于复杂数据类型则需要做一些额外的配置.

## 简写语法

我们先对简单数据类型进行监视. 基本的代码语法如下:

```js
data: {
	words: "lc"
},
waich: {
	// 方法名和需要监视的属性同名
	words(newValue, oldValue){
		// 可以获取新的值以及旧的值
		// 进行业务逻辑
	}
}
```

## 业务实现

我们可以写一个模拟翻译的效果出来. 我们开始代码的编写部分. 下面的代码有如下注意点:

1. 翻译后的结果需要使用一个变量来储存
2. 需要做防抖处理
3. async 函数以及 await 方法的使用需要注意

```html
<script>
    const app = new Vue({
        el: '#app',
        data: {
            /*定义输入的数据*/
            words: '',
            /*定义后面的 翻译后的结果*/
            result: "",
            /*定义变量 记录延时器ID*/
            timer: null
        },
        /*我需要监视一个简单类型 直接写就好*/
        watch: {
            /*new是变化后的值 我们一般用不到后面的oldValue*/
            /*存在网络请求 使用async await*/
            words(newValue, oldValue) {
                // 该方法在words变化的时候调用
                // 拿到数据了, 我们进行请求就好.
                // NOTE 这里需要做防抖优化 延迟执行, 一段时间没有再次触发才会执行
                // NOTE 否则不执行
                clearTimeout(this.timer);
                this.timer = setTimeout(async () => {
                    const res = await axios({
                        url: 'https://applet-base-api-t.itheima.net/api/translate',
                        params: {
                            words: newValue
                        }
                    })
                    // 拿到数据了 进行渲染就好
                    this.result = res.data.data;
                }, 1000)
            }
            /*
            如果是对象的某个子属性 则需要使用 对象名.属性名 然后一样
             */
        }
    })
</script>
```

现在, 一个模拟翻译的效果就实现出来了!

![|600](../../../../_attachments/GIF%202025-5-22%2021-23-10-20260209001318-ipji9fz.gif)

## 完整写法

还是上面的小案例, 我们其实并没有实现功能. 我希望在语言的部分能够选择语言后就重新进行翻译. 一般来说, 我们会把属性的内容以及需要翻译的内容放在一个对象中, 方便进行传输数据.

我们如果需要监视一个对象中的所有属性, 则可以使用点的方法, 但是一个对象如果有太多的属性, 这种方法就显然不合理了. 于是我们需要用到 watch 侦听器的完整写法了!

```js
data: {
	obj: {
		words: "",
		lang: ""
	}
},

// 监听如上数据

watch: {
	obj: {
		// 深度监视
		deep: true,
		handler (newValue) {
			// 处理新的数据即可
		}
	}
},
```

更改刚才写的代码:

```html
<div id="app">
    <div class="query">
        <span>翻译成的语言：</span>
        <!--绑定语言 注意不能乱写-->
        <select v-model="transObj.lang">
            <option value="italy">意大利</option>
            <option value="english">英语</option>
            <option value="german">德语</option>
        </select>
    </div>
    <!-- 翻译框 -->
</div>
<script>
    const app = new Vue({
        el: '#app',
        data: {
            transObj: {
                words: '',
                /*修改语言的部分*/
                lang: 'english'
            },
            result: "",
            timer: null
        },
        watch: {
            // 这里需要使用完整的写法!
            transObj: {
                // 开启深度监视
                deep: true,
                handler(newValue) {
                    clearTimeout(this.timer);
                    this.timer = setTimeout(async () => {
                        const res = await axios({
                            url: 'https://applet-base-api-t.itheima.net/api/translate',
                            params: {
                                words: newValue
                            }
                        })
                        // 拿到数据了 进行渲染就好
                        this.result = res.data.data;
                    }, 300)
                }
            },
        }
    })
</script>
```

现在, 就算修改选择框, 也会自动的进行更新了!

![|550](../../../../_attachments/GIF%202025-5-22%2021-33-33-20260209001318-hyxhnra.gif)
