### Object
Object in Alice Engine is an extension of `PIXI.Sprite`

An object can be initiated with an image. It has important visual property like location, scale, alpha, visibility. And it also has interactive property like clickable and draggable. (In Alice Engine, to best support drag and click event, we divide the single interactive property in PIXI into clickable and draggable.)


### Scene
Scene in Alice Engine is `PIXI.Container`. 

The concept of a scene is actually a container that contains a list of objects and displays them in depth order.