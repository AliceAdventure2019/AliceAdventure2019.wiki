# Overview

Before we parse the file, we first need to manage the Build folder which will hold the compiled code.
The general structure of the folder is:

       -[project name]-Build
       |__Resources
       |    |__Assets
       |    |__pixi
       |    |  |__pixi.js
       |    |  |__pixi-sound.js
       |    |  |__pixi-sound.js.map
       |    |  |__pixi.extra-filters.js
       |    |  |__pixi.extra-filters.js.map
       |    |  |__pixi-multistyle-text.js
       |    |  |__pixi-multistyle-text.js.map
       |    |  |__PIXI.TextInput.js
       |    |
       |    |__aliceAPI.js
       |
       |__chrome.bat
       |__game.js
       |__index.html

## Resources

_Resources_ contains the _Assets_, _pixi_, and `aliceAPI.js`. _Assets_ include all the images and sound required by the game and _pixi_ contains the graphic pillars which `aliceAPI` relies on.

`SimpleParser.js` will copy every image/sound referenced in the `.aap` file to the Assets folder. `FileSys.js` will copy the _pixi_ folder and `aliceAPI.js` from `./AnotherAliceAdventure/Libraries/`

## Chrome.bat

If you want to run the game using **Chrome**, please run this file.

## game.js

game.js is the game file compiled from the project `.aap` file.

## index.html

`SimpleParser.js` will write a standard HTML file to hold the canvas. Run this if your browser is not **Chrome**.
