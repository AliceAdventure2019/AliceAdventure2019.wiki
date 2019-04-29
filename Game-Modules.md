## Scene Manager

Scene manager is a module to handle all scene transitions in the game, which means it controls which group of objects to show on the screen.

The scene manager has a parent container which contains all the scene containers in the game. The property, current scene, stores the reference of a scene, and it will be always visible.

All puzzles with the goal _go to a scene_ will request a scene transition as results.

## Inventory

Inventory is an important component in typical point & click adventure games. It is a space where players can collect, store, and use objects through different scenes. In the game, players can and drag and drop items (if enable `game.clickToUse = true`, players will need to click and select **Use** in menu) in the inventory, and they can click the up and down buttons or scroll the mouse wheel to turn pages.

In the engine, we provide an grid user interface like a shelf on the right side of the main game view.

The essence of the inventory is actually the same as a scene, but it has its default background and several special rules for displaying and interacting with the objects.

As for the background, the inventory is constructed by square image units, so the inventory view size is dynamic to the game canvas height and the grids number of the inventory. The inventory has a parent container which contains all the objects in the inventory.

As for the rules, once an object is added into the inventory, it will be placed on the next available grid, be scaled down to fit in the grid and be set to be draggable by default (again, if enable `game.clickToUse = true`, this will not happen). Whenever an object is added or remove from the inventory, or the visibility of objects in the inventory is changed, the inventory update method will be called to relocate visible objects in the inventory.

All puzzles with the goal _get an item_ will perform adding an item into the inventory as results.

## Message Box

Message box is where to show dialog or text information in the game.

In the game view, there will be a small window at the bottom of the game view and it's size is dynamically responding to the resolution of the game.

All puzzles will generate related messages respectively. Also, when user add hint for player or conversation on an object, player will also be able to see them in game by clicking corresponding options in object menu.

## Sound Manager

The sound manager wraps up the PixiJS sound lib, and manages a dictionary of sounds. It provides playing sound function and stoping sound function.

## Reaction System

Reaction system provides general-purposed APIs that will be used by puzzle system or for constructing object properties.

1. `transitToScene` will let player to go to another scene.
2. `addToInventory` will add an item into the inventory.
3. `removeObject` will remove an object (in scene or in inventory) from the game.
4. `makeClickable` and `makeUnClickable` will modify if the object is clickable in game.
5. `makeDraggable` and `makeUnDraggable` will modify if the object is draggable in game.
6. `showObjectDescription` will add **look at** option to an object if the object has non-empty _hint for player_ property in tool.
7. `showObjectConversation` will add **talk to** option to an object if the object has non-empty _conversation_ property in tool.
