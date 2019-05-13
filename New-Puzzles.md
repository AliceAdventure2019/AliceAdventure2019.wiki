To add a new puzzle, developers need to enable the editor to produce the project file with the new puzzle id, enable the compiler to recognize the new puzzle and generate the right game code.

## Preparation

- When adding a new type of puzzle, you will need to figure out what is the goal of this puzzle and what is the solution to it. For now, we have 2 goals and several solutions under each goal. By figuring out the goal and the solution, you will know what goal/solution you need to add to the tool.

- Define an id for the new goal/solution, and define the data format according to the current puzzle data format.

## Editor

- In `Puzzle.js`, add your new goal/solution to `goalOptions`, `howOptions` or `challengeTypeOptions`
- Update `checkFinish()` and `checkValidity()` to support your new goal/solution
- In `PuzzleBuilder.js`, copy your new goal/solution to its corresponding place (howOptions/challengeTypeOptions)
- In `index.html`, add data fields in the HTML structure. Use `v-if` and `v-else` to show your puzzle at the right time

## Compiler

- In `SimpleParser.js`, first, find the correct spot according to the defined puzzle id in `PuzzleParser`. Then add the correct parser function call there. Next, you want to implement the real parser function for this specific puzzle. Below the comment `----PUZZLE TRANSLATION----`, you can find various of existing puzzle parser functions. Use them as a reference.

## Engine

- In `aliceAPI.js`, create a new function with a proper name in `AlicePuzzleSystem`. Check any existing puzzle functions for reference. Since if you implemented everything in `SimpleParser.js` correctly, this puzzle function will be called in the generated `game.js`, at any time, you can test if your function works by writing the function or manually add the function call in either `game.js` file.

## Example

Suppose you want to have a **combine items** puzzle.

1.  It is a new solution to 'Get an item' goal.
2.  The solution should be 4 and it requires 2 `howObject`s
3.  In `Puzzle.js`, add `{ id: 4, howName: 'Combining Item and Item ', description: 'By combining: '}` to `howOption`
4.  Still in `Puzzle.js`, in function `checkFinish()`, under `else if (this.goal.id === 1)` add:

```js
else if (this.how.id === 4) {
  if (this.howObject[0].id >= 0 && this.howObject[1].id >= 0) {
    return true;
  }
}
```

Do the similar thing in `checkValidity()` function.

4. In `PuzzleBuilder.js`, for `howOptions`, under `case 1:` add:
```js
{
  id: 4,
  howName: 'By Combining Item and Item ',
  description: 'By combining: '
}
```

5. In `index.html`, find the div with class `how-block`, add:

```html
<div v-if="currPuzzle.how.id === 4">
  <div class="progressive-builder-title">Ingredient A is</div>
  <select
    class="how-object-select"
    v-model="currPuzzle.howObject[0]"
  >
    <option disabled :value="{id : -1}"> Select an option </option>
    <option
      v-for="object in objectDict"
      :disabled="object.sceneId"
      v-html="object.sceneId?object.name:`&nbsp&nbsp&nbsp&nbsp${object.name}`"
      v-bind:value="object"
    ></option>
  </select>
  <div class="progressive-builder-title">Ingredient B is</div>
  <select
    class="how-object-select"
    v-model="currPuzzle.howObject[1]"
  >
    <option disabled :value="{id : -1}"> Select an option </option>
    <option
      v-for="object in objectDict"
      :disabled="object.sceneId"
      v-html="object.sceneId?object.name:`&nbsp&nbsp&nbsp&nbsp${object.name}`"
      v-bind:value="object"
    ></option>
  </select>
</div>
```

6. Also in `index.html`, find a `span` with class `puzzle-box`, add this snippet under `<span v-if="puzzle.how.id >= 0">`:

```html
<span v-if="puzzle.how.id == 4">
  by combining
  <span
    :class="['my_badge', 'badge-state', currHighlight == puzzle.howObject[1].id ? 'highlightObject' : '']"
    @mouseover="currHighlight = puzzle.howObject[1].id"
    @mouseleave="currHighlight = null"
    >{{ puzzle.howObject[1].name }}</span
  >
  with
  <span
    :class="['my_badge', 'badge-state', currHighlight == puzzle.howObject[0].id ? 'highlightObject' : '']"
    @mouseover="currHighlight = puzzle.howObject[0].id"
    @mouseleave="currHighlight = null"
    >{{ puzzle.howObject[0].name }}</span
  >.
</span>

```

7.  In `aliceAPI.js`, you must create and implement a method called `combinePuzzle` in `AlicePuzzleSystem`.
8.  In `SimpleParser.js`, create a switch case at the correct location based on this puzzle's id, let's say `1-4`, then at switch case `goal = 1`, `how = 4`, you add `toReturn = translateCombinePuzzle.call(this, puzzle.args, callback);`.
9.  Implement `translateCombinePuzzle` - beware to write the identical function name as in `aliceAPI.js`, and specify the arguments correctly in order.

