## Shader 的基础使用

假设我们希望子弹击中无人机的时候，无人机变成白色一下，然后变回来，这种应该怎么做呢？

我们可以使用 Shader 来实现。来到无人机节点，直接查看 Sprite2D 节点，看看右边的 Material 部分，创建一个材质：

![image](../../../../_attachments/image-20260922105917-hyvcud6.png)

这里一定选择下面这个，ShaderMaterial；随后继续点击，可以看到下面有一个 Shader 部分：

![image](../../../../_attachments/image-20260922105951-9nagzd6.png)

这里新建一个着色器，然后选择：

![image](../../../../_attachments/image-20260922110033-3t9je68.png)

这里文件一般放在 shaders 目录中，方便管理；随后，下方就会出现一个着色器编辑区域了：

![image](../../../../_attachments/image-20260922110135-ughntaa.png)

然后这个输出不是我们需要的，点击左上角的顶点，改一下：

![image](../../../../_attachments/image-20260922110213-qv1jjz7.png)

然后右键空白区域，新建一个 ColorConstant 节点：

![image](../../../../_attachments/image-20260922110315-l95gupu.png)

如果直接连线到刚在 Output 的 Color 部分：

![image](../../../../_attachments/image-20260922110341-dd0oohl.png)

就可以看到，上面的内容已经变成了纯白色了。（这里 Godot 进行了自动转换）

## 实现击中效果

无论如何，其实上面的用不到；我们新建另外一个 ColorParameter 节点：

![image](../../../../_attachments/image-20260922110728-9waz4wp.png)

这里可以设置默认值，默认值设置为白色，然后可以看到效果和刚才的是一致的；那么为什么我们需要用这个节点呢？

因为他可以在检查器面板进行实时修改：

![image](../../../../_attachments/image-20260922110841-m5r822z.png)

我们添加更多的节点，通过计算来实现更好的效果：

![image](../../../../_attachments/image-20260922111139-mgss0mo.png)

这里通过 Mix 节点，混合了两种颜色，并且提供了一个浮点参数，这样我们就可以在脚本中控制了。

```gdscript
func hit():
	health -= 1
	if health <= 0:
		explode()
	var tween = create_tween()
	tween.tween_property($AnimatedSprite2D.material, 'shader_parameter/Progress', 0.0, 0.3)
	tween.tween_property($AnimatedSprite2D.material, 'shader_parameter/Progress', 1.0, 0.5)
```

至此，无人机就有击中效果了：

![recordfile](../../../../_attachments/recordfile-20260922111621-276gbkt.gif)
