# Puzzles

Puzzle modules composes the major game logic and make the game fun.

## Puzzle System

Puzzle system contains APIs of all kinds of puzzles that users can created in the tool. There are two goal of puzzles, and each of them has options to reach the goal:

1. Go to a scene
   - through an entrance
2. Get an item

   - by picking it up
   - by collecting from an container
   - by trading with a character

You can also add optional challenges on entrance and container:

1. A key lock
2. A password lock
3. A guard
4. A switch lock

There are also some utility functions:

1. `showWinningState` will display the winning screen if a puzzle which is set as the winning condition get solved.
2. `createMenu` will create the in-game menu for an object by calling constructor of `Menu`.

## Event System

In Alice event system, each event is registered with a unique message and a callback function which contains the conditions checking and reactions inside.　 Currently the event system will never be used solely but will only be called by some puzzles.

The event system now supports 5 kinds of different events.

**(1) when clicking on an object**

Emitter: click event is registered on the object(PIXI Sprite). When the sprite is clicked it will directly call the handler function

Handler: handler is the DIY_CLICK function of an object instance.

**(2) when using object A on object B**

Emitter: when an object is dropped, the system will test if the object collides with the objects in current scene or inventory. And emit a ‘using A on B' message to the event system.

Handler: When receiving a registered event message, the system will call the callback function of it.

**(3) when combining object A and object B**

Emitter: when an object is dropped, the system will test if the object collides with the objects in current scene or inventory. And emit a ‘combine A with B’ and ‘combine B with A' message to the event system.

Handler: When receiving a registered event message, the system will call the callback function of it.

**(4) when state changes**

Emitter: when a state is changed by a set state reaction, the state manager will set up the new value and also check if the new value is different with the old value. If so, the state manager will emit ’state S changes to V’ message.

Handler: When receiving a registered event message, the system will call the callback function of it.

**(5) when entering a scene**

Emitter: when a scene transition happens, the scene manager will emit a ’transit to scene S’ message to the event system

Handler: When receiving a registered event message, the system will call the callback function of it.
