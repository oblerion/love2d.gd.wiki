## start
Copy Love2d.gd in your project.<br>
Create 2d scene.<br>
Create main.gd script for Node2d in scene, like it:
```
extends Love2d
func Load(): pass

func Update(delta): pass

func Draw(): pass

```
main.gd is derivate of Love2d, it need to initialize Load,Update,Draw function

You can import love2d function in other script with it:
```
extends Node2d
var love = get_node(".")
var img = love.graphics_newImage("test.png")
```