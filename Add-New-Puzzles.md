To add a new puzzle, developers must do the following steps:

## Preparation

## Editor

## Compiler

- In `SimpleParser.js`, first, find the correct spot according to the defined puzzle id in `PuzzleParser`. Then add the correct parser function call there. Next, you want to implement the real parser function for this specific puzzle. Below the comment `----PUZZLE TRANSLATION----`, you can find various of existing puzzle parser functions. Use them as a reference.

## Engine

- In `aliceAPI.js`, create a new function with a proper name in `AlicePuzzleSystem`. Check any existing puzzle functions for reference. Since if you implemented everything in `SimpleParser.js` correctly, this puzzle function will be called in the generated `game.js`, at any time, you can test if your function works by writing the function or manually add the function call in either `game.js` file.

## Example

Suppose you want to have a **combine items** puzzle.

1.  In `aliceAPI.js`, you must create and implement a method called `combinePuzzle` in `AlicePuzzleSystem`.
2.  In `SimpleParser.js`, create a switch case at the correct location based on this puzzle's id, let's say `1-4`, then at switch case `goal = 1`, `how = 4`, you add `toReturn = translateCombinePuzzle.call(this, puzzle.args, callback);`.
3.  Implement `translateCombinePuzzle` - beware to write the identical function name as in `aliceAPI.js`, and specify the arguments correctly in order.
4.  Try making this puzzle in the editor, and then test if this puzzle is correctly parsed from `.aap`, and correctly implemented.
