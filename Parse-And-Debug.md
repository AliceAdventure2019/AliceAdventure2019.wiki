# Overview

`SimpleParser.js` parses the `.aap` file, report the syntax error, semantic errors, and invalid-path error. After successfully parsing the JSON, `SimpleParser.js` will generate `JS` code and a `HTML` file.

## The General Order of Parsing

- Use `fs-extra.readJsonSync` to parse the `JSON` file

- When going through the project data, if any syntax, semantic, and invalid-path error occurs, `Compiler` will stop parsing immediately and report the error to front-end. Errors include:

  1. Setting error: the number of grim in the inventory must be larger than or equal to 5.

  2. Invalid-path error:

     - File path does not exist.

     - The file extension does not match `jpg/jpeg/png` for images or `wav/mp3` for audio.

  3. Syntax error: since the front-end has invalid puzzle checking, we generally don't need to worry about syntax error. To make sure avoid any potential problem, each puzzle parser will check any invalid argument. For example, the reported error could be:

     `ERROR: for puzzle [Get an item from a key locked container], you must reference object to get, the container object and the key object before run it. If you don't need this puzzle module, please delete it.`

  4. Semantic error:

     - Type checking: For example, `Error: x and y of the position[x,y] must be defined as numbers.`

     - Scope checking: It will report an error if an interaction references ID of a nonexistent object, state, or scenes.

## The General Order of Code Generation

1. Check if the project file is successfully parsed and contains all the required structure.

2. Check if everything in the setting is right.

3. Generate code to set up the game.

4. Generate code to set up the SoundList and SceneList for later reference.

5. Generate code for the properties of each object.

6. Generate puzzle modules.

7. Find the start scene, and generate code to start the game.

If any step encounters an error, `Compiler` will stop immediately and report the error message to the front-end.
