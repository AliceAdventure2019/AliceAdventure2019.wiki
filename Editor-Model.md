The models contain all the data of the game and the editor. It is either binded by Vue.js for the player to change, or modified by the controllers.

## GameProperties

`GameProperties` is the most important model of the editor. It holds all the data of a single adventure game, including the scenes, the objects, the puzzles, the imported sounds and the imported images. It uses the singleton pattern and allows the developers to do CRUD to its data.

## Image

`Image` is used to import custom images. It has only two fields: `src` and `name` and provides the interface to import from the hard disk.

## Puzzle

`Puzzle` is the model of a single puzzle in the editor. It has all the data required by the puzzle such as the goal and how and allows the developers to do CRUD to them as well. It's quite self-explainatory but for more information about what the data means, check [JSON file](https://github.com/AliceAdventure2019/AliceAdventure2019/wiki/JSON-File-Format).

## Scene

`Scene` is the class of a scene in the game. It mainly maintains the all the required information of a scene. One thing to be noted is that its `container` is a PIXI container and its background is its first child, a PIXI sprite of the tutorial background.

## SceneObject

`SceneObject` is one of the most complex files of the project. It mainly represents an object in a scene and its `sprite` is a PIXI sprite. The complexity is brought by the interactions to add objects into the scene. There are three types of adding interaction:

1. Add a backdrop to the scene
2. Add an object to the scene
3. Add an object into a container/character

Thus, the file needs to check whether the newly added object is a backdrop. It is a backdrop when the image is dragged from the `backdrop` folder or it is the first object of the scene. After that, the file needs to check whether the drag end point is overlaying on another object. If so, the object might be the content of the container.

Also, since the page is using HTML elements but the scene window is displayed by PIXI, so there are two event source: from the outside HTML element (when draging from the library into the scene) and from the PIXI canvas (when moving objects around). The outside event messaging is somewhat broken so all the events from outside are forwarded by the `SceneView` file. This adds another layer of complexity to the interactions.

p.s. If `bindScene.id` is negative, it means that this object is contained by a container.

## Sound

Same as `Image`, `Sound` is a class to load local sound files into the editor.
