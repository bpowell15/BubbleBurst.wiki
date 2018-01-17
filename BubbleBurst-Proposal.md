
# BubbleBurst

### MVP
  Bubble burst is a color combination game, interacted with by a player shooting different color bubbles at the opposite side of a pre-populated board. The goal is for three or more of the same colors to touch and in turn, be removed from the board. A level is won if the board is cleared and lost if too many bubbles fill the board and reach the bottom. Each new level introduces more bubbles to start the level and adds rows at decreasing intervals.

**BasicFunctionality**
  - [ ] Start and reset the board
  - [ ] Shoot bubbles
  - [ ] Remove bubble clusters and any dependent bubbles from the board 
  - [ ] GameOver?Won?Lost?

  - [ ] Styling
  - [ ] ReadMe

### Gameplay
  1. The board initializes with an assorted pattern of five color variations of equivalent sized bubbles
  2. The player aims and shoots a single bubble at the collection of bubbles in an attempt to bring three or more bubbles of the same color into contact. (The board can start with more than three bubbles of the same color touching)
  3. If three or more bubbles of the same color come into contact they are removed from the board.
  4. Any bubbles that were supported by the set of same color bubbles are also removed.
  5. Rows of bubbles are added to the top of the board based on  X amount of turns, making it harder to clear.
  6. If the player can manage to clear the board of all bubbles the level is won.
  7. The game is lost if any bubble passes the line the player is shooting from.


### Wireframes
![BubbleBurstLayout](https://i.imgur.com/FmhxWDb.png "BubbleBurstLayoutoi0")

### Technologies
  JavaScript, Canvas



### TimeLine
**WK10D3** <br>
  create board <br>
  create grid with odd rows shifted <br>
  create bubble <br>
  populate board with bubbles <br>
  create a "shot direction indicator" <br>
  follow mouse with shooter <br>
**WK10D4** <br>
  make bubble shoot <br>
  make bubble bounce <br>
  add bubble to grid if it hits <br>
    top or other bubble <br>
**WK10D5**   
  find clusters <br>
  detect clusters that may now be  detached <br>
  Add row of bubbles to top after x amount of turns <br>
  Add sound effects
  Check for GameOver <br>
