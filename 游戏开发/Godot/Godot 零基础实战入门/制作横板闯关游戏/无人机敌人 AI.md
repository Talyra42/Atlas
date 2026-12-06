## 设计需求

对于无人机来说，我们需要实现：

- 当玩家进入范围时开始向玩家移动
- 靠近以后，停下来，并且爆炸
- 如果被子弹射中三次，也停下来爆炸

## 创建敌人节点并设置动画

这里的动画非常简单，所以可以使用 AnimatedSprite2D 节点，配合内部的帧来实现：

![image](../../../../_attachments/image-20260918110539-dolp5j3.png)

这里记得开启动画循环。

## 配置碰撞和检测

随后继续配置无人机的碰撞，这里使用一个圆形的碰撞体积即可：

![image](../../../../_attachments/image-20260918110733-o12xnu1.png)

对于检测区域，创建一个 Area2D，然后还是使用圆形区域，拉大一些：

![image](../../../../_attachments/image-20260918110922-q5amxn2.png)

为了能够碰撞地形、玩家和子弹，需要设置一下碰撞掩码：

![image](../../../../_attachments/image-20260918111315-dtxadoa.png)

另外，这个是给无人机添加的 Collision 掩码，别忘了 Area2D 也是需要配置这个掩码的，和这个保持一致即可。

## 实现跟随玩家

随后给无人机创建脚本，并且把检测区域的 body_entered 信号连接进去：

![image](../../../../_attachments/image-20260918111328-prizcwb.png)

随后编写代码：

```gdscript
extends CharacterBody2D

var direction: Vector2
var speed = 400
var player: CharacterBody2D

func _on_detection_area_body_entered(body: Node2D) -> void:
	if body.name == "Player":
		player = body

func _physics_process(delta: float) -> void:
	if player:
		var dir = (player.position - position).normalized()
		velocity = dir * speed * delta
		move_and_slide()
```

这里不能直接传入的设置为玩家，必须要判断名称，不然墙体也会被算入进去。

现在无人机就会跟随玩家了：

![recordfile](../../../../_attachments/recordfile-20260918114244-xca3q51.gif)

## 无人机停止移动

当玩家离开检测区域，自然需要停止移动，这里还是使用信号，不过使用 body_exited 信号，然后大概还是一样，判断名称之类的：

```gdscript
func _on_detection_area_body_exited(body: Node2D) -> void:
	if body.name == "Player":
		player = null
```

这样就实现了无人机的停止了。

## 爆炸功能

新建一个 Sprite2D，并且新建对应的 AnimationPlayer，设置好不同的帧（0.1 秒每帧）：

![image](../../../../_attachments/image-20260918115621-op6y27f.png)

随后再次新建一个 Area2D 用来检测是否和玩家碰撞，然后产生爆炸效果。

![image](../../../../_attachments/image-20260918115819-9r2kjn0.png)

这里一定要设置好 Mask 为玩家，其他的都不需要检测。

随后连接信号，让无人机触发爆炸效果：

```gdscript
func _on_collision_area_body_entered(_body: Node2D) -> void:
	# 停止移动
	speed = 0
	# 隐藏本体
	$AnimatedSprite2D.hide()
	# 展示爆炸动画
	$ExplosionSprite.show()
	# 播放动画
	$AnimationPlayer.play("explode")
	# 等待播放完成
	await $AnimationPlayer.animation_finished
	# 销毁自己
	queue_free()
```

这样就实现了一个完善的无人机碰撞 + 销毁动画了：

![recordfile](../../../../_attachments/recordfile-20260918120256-k352ipc.gif)

## 子弹击中销毁功能

子弹可以击中很多东西，比如地形，或者是无人机。这里直接把脚本写入子弹中，正好子弹就是一个 Area2D，可以连接信号。

这里先进行一个思考：子弹碰到东西以后，肯定是需要销毁的，不管碰到什么；只不过，碰到无人机，需要让无人机销毁。

所以，这段代码可以这么写：

```gdscript
func _on_body_entered(body: Node2D) -> void:
	if "hit" in body:
		body.hit()
	queue_free()
```

随后，给无人机实现这个 hit 方法，进而实现扣血，或者是爆炸的效果：

```gdscript
var health = 3

func hit():
	health -= 1
	if health <= 0:
		# 停止移动
		speed = 0
		# 隐藏本体
		$AnimatedSprite2D.hide()
		# 展示爆炸动画
		$ExplosionSprite.show()
		# 播放动画
		$AnimationPlayer.play("explode")
		# 等待播放完成
		await $AnimationPlayer.animation_finished
		# 销毁自己
		queue_free()
```

这样就实现了击中三次后爆炸的效果了：

![recordfile](../../../../_attachments/recordfile-20260918121428-qrzci72.gif)

> 这里我们直接复制代码了，更好的做法是抽象一个函数 explode，随后在爆炸的时候直接调用函数。
>
> 优化后的代码如下：
>
> ```gdscript
> func explode():
> 	# 停止移动
> 	speed = 0
> 	# 隐藏本体
> 	$AnimatedSprite2D.hide()
> 	# 展示爆炸动画
> 	$ExplosionSprite.show()
> 	# 播放动画
> 	$AnimationPlayer.play("explode")
> 	# 等待播放完成
> 	await $AnimationPlayer.animation_finished
> 	# 销毁自己
> 	queue_free()
>
>
> func _on_collision_area_body_entered(_body: Node2D) -> void:
> 	explode()
>
>
> func hit():
> 	health -= 1
> 	if health <= 0:
> 		explode()
> ```
