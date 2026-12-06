## 引入

这次创建场景的时候，选择创建用户界面场景：

![image](../../../../_attachments/image-20260916163528-3o6p5w6.png)

这次是绿色节点了，我们可以添加更多的绿色节点来搭建这个用户界面；添加以后，会出现一个红框 + 绿色的边角：

![image](../../../../_attachments/image-20260916163636-jdh7ex8.png)

## 添加 ColorRect

直接添加；并且选择布局模式为锚点模式，这样这个矩形就覆盖整个页面了：

![image](../../../../_attachments/image-20260916163758-4qhhtkg.png)

当然也可以自定义，比如自定义距离之类的。

## 创建标题页面

其实就是搭建页面，如下，设置背景颜色，然后添加一个 Label 文本，设置内容；随后设置字体大小和字体即可：

![image](../../../../_attachments/image-20260916164246-ft48f9n.png)

随后优化优化，页面就有了：

![image](../../../../_attachments/image-20260916164617-7ldwzj3.png)

## 创建游戏内 UI

大概就是新建一个 Canvas Layer，然后里面的内容就会自动跟随相机了。

新建一个 ScoreTimer，然后信号绑定到 Game 场景：

![image](../../../../_attachments/image-20260916165325-vq8lrwv.png)

随后创建好一个页面：

![image](../../../../_attachments/image-20260916165310-dle17du.png)

在代码中修改文本即可：

```gdscript
func _on_score_timer_timeout() -> void:
	score += 1
	$CanvasLayer/Label.text = 'Time elapsed: ' + str(score)
```

当然，也可以进行美化，设置字体之类的：

![image](../../../../_attachments/image-20260916165605-yah8e4k.png)
