# Overview

`.aap` file is the standard format for Another Alice Adventure to save/load project data. The file format is identical to`JSON`. It also serves as a bridge between front-end and back-end: the Compiler will parse these object data and project settings into a `.js` file, the functionality of which depends on Another Alice Adventure Engine API `aliceAPI.js`. Each scene, object, puzzle, and sound has an unique ID, so the Compiler will use this ID to access these data.

## SceneList

SceneList is a list of scenes that are added to the game.

- **ID**: `number` the unique id of this scene.

- **name**: `string` the name that user give to it.

- **narrative**: `string` the narrative of this scene.

## ObjectList

ObjectList is a list of object properties. In AliceAdventure, each object must have following properties:

- **ID**: `number` the unique id of this object.

- **name**: `string` the name of this object.

- **src**: `path` the path of the texture this object is using.

- **pos**: `{number, number}` the position of this object on the canvas. The default setting is the center of the canvas.

- **anchor**: `{number, number}` The anchor sets the origin point of the texture. The default setting is {0.5,0.5} means the texture's origin is centered. Setting the anchor to 1,1 would mean the texture's origin point will be the bottom right corner.

- **scale**: `{number, number}` The scale factor of this object. The default setting is {0.5, 0.5}.

- **clickable**： `boolean` True if this object can react to mouse-click.

- **draggable**: `boolean` True if this object can react to mouse dragging from one position on the screen to another.

- **bindScene**: `number` The id of the scene that this object belongs to.

- **description**: `[string` The description (hint for player) of this object.

- **conversation**: `string` The conversation happened for this object.

- **content**: `[{number, string}]` The list of contents in this object (if the object is a container or a trader). Each content consists of its id and its name.

- **parent**: `number` The id of the container/trader object that this object belongs to. -1 if not a content.

## PuzzleList

PuzzleList is a list of puzzle modules, which is composed of:

- **id**: `number` The id of this puzzle module.

- **type**: `{number, number, number, number}` The type of this puzzle module. For all entries, -1 stands for not used.

  | Index | Data Type | Description |
  |-------|-----------|-------------|
  | 0 | number | Indicate what the goal is. 0 = go to a scene, 1 = get an item.
  | 1 | number | Indicate how to reach this goal. 0 = By entering through an entrance, 1 = by picking it up, 2 = by collecting it from a container, 3 = by trading with a character.
  | 2 | number | Indicate if it is locked/guarded. 4 = it is locked/guarded, 5 = it is not locked/guarded.
  | 3 | number | Indicate how to access it. 0 = by using a key, 1 = by inputting a password, 3 = by giving something to the guard, 4 = by operating a trigger.

  &nbsp;&nbsp;Example:
  - `{0, 0, 4, 1}` means go to a scene by entering through an entrance which is locked by password.
  - `{1, 2, 5, -1}` means get an item by collecting it from an unlocked container (-1 at last index because there is no lock/guard for the container).

* **args**: `[number, number, number, number/string, number, number, boolean]` The arguments used for this puzzle module. Not all entires are required for a puzzle, so -1 means not used or not specified.

  | Args Index | Data Type        | Description                                                                                                                                                                                   |
  | ---------- | ---------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
  | 0          | number           | Indicate the id of the goal object. Could be an entrance or a collectible item. It will never be -1.                                                                                          |
  | 1          | number           | Indicate the id of first object needed for "how to reach this goal". Most puzzles will require this field.                                                                                    |
  | 2          | number           | Indicate the id of second object needed for "how to reach this goal". Currently, only "get an item by trading with a character" will use it as the object you need to give to that character. |
  | 3          | number or string | Indicate the first component if the object has a lock/guard. It could be the id of solution object (for key and switch), or password string, or the id of guard object.                       |
  | 4          | number           | Indicate the second componenty if the object has a lock/guard. Currently only used for the id of item you need to give to the guard.                                                          |
  | 5          | number           | Indicate the id of customized sound. -1 if the sound is not customized.                                                                                                                       |
  | 6          | boolean          | Indicate if this puzzle is the winning condition. Only 1 puzzle module can be set as the winning condition.                                                                                   |

  &nbsp;&nbsp;Example:

  - a puzzle of "get item from a key-locked container" could have args `15, 6, -1, 8, 23, true`, means this is a puzzle that you get item with id `15`, from container with id `6`, but you must unlock it using a key with id `8`. You set a customized sound with id `23`, and it is a winning condition.

## SoundList

SoundList is a list of all sounds can be chosen as a puzzle module's customized sound. Including all sounds that come with the tool and are imported by users.

- **id**: `number` The id of this sound file.

- **name**: `string` The name of this sound file.

- **src**: `path` The path of this sound file. All sounds coming with this tool are using relative directory, however user imported sounds are using the file's actual directory in user's disk. By this nature, even though the imported sounds will be copied into the build, however the `JSON` file only will not let user use the imported sound in editor if using different device. It is a potential feature that can be added in the future.

## Settings

Settings are the game settings which specifies the following properties:

- **resWidth**, **resHeight**: `number` The resolution width and height for the game canvas. The resolution is 1024 x 576.

- **inventoryGridNum**: `number` the size of one page of the inventory.

- **startScene**: `number` the id of the initial scene of the game.

- **projectName**: `string` the name of this game.

## ProjectData

The project data for the front end.

- **idCounter**: `number` the current (last) id this project is using. The id is always accumulating even if the user deletes an object / scene / interaction.

- **viewWidth**, **viewHeight**: `number` the width and the height of the canvas in the editor. So the actual position in the game.js file should be

  &nbsp;`x = saved_x * resWidth / viewWdith;`

  &nbsp;`y = saved_y * resHeight / viewHeight;`
