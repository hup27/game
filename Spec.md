# **2048 Game Specification**

## **1\. Controls**

* Use the **arrow keys** (↑, ↓, ←, →) to move all tiles in the selected direction.  
* On mobile, swipe in the desired direction to move tiles.  
* Press **New Game** to restart the game.  
* Press **Undo** to reverse the previous move (if supported).

## **2\. Rules**

* The game is played on a 4×4 grid.  
* Each move shifts all tiles as far as possible in the selected direction.  
* When two tiles with the same value collide, they merge into one tile with their combined value.  
* Each pair of tiles can merge only once per move.  
* After every valid move, a new tile appears in an empty cell. The new tile is either a 2 (90% probability) or a 4 (10% probability).  
* Invalid moves that do not change the board do not generate new tiles.  
* The player's score increases by the value of each newly merged tile.

## **3\. Win/Lose Conditions**

* **Win:** The player creates a tile with a value of 2048\.  
* **Lose:** The player has no empty cells and no adjacent tiles with matching values, meaning no valid moves remain.  
* After reaching 2048, the player may choose to continue playing.  
* Display the final score when the game ends.

## **4\. Commit Requirements**

* Commit the implementation with the message: `feat: implement 2048 game`.  
* Ensure all controls, tile movements, merging logic, score tracking, and win/lose conditions work correctly before committing.  
* Verify that the game handles edge cases, including full boards, invalid moves, and multiple merges in a single move.

**5\. Visual and 1024 Variant Changes**

* High-value tiles (\`1024\` and \`2048\`) use a teal-green background (\`\#63a98b\`) instead of gold.  
* The \`v2\` variant changes the game’s target from \`2048\` to \`1024\`. Its title, instructions, board label, win condition, and win/continue messages should all reflect \`1024\`.  
* Tiles above the variant’s target use the high-tile styling. The original game retains its \`2048\` target.

