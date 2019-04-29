# Compiler

## Overview

The compiler takes `.aap` file from the front-end to generate `.js` and `.html` game files, and include all required assets and scripts to the build directory.

## Script Structure

### \* `Compiler.js`

The script containing the main function to process the file parsing.

### \* `FileSys.js`

It copies the required files to the build directory.

### \* `SimpleParser.js`

It parses the `.aap` file into the actual `.js` game file.

### \* `test.js`

By specify the file path, you can test if your compiler works on the specified `.aap` file without opening the tool by running this script.
