# Short explanation of flags and ways to control game

In that implementation of Alice's chess create small amount ways to control game. First of all is way to start and to stop game. First made via creation object of "Game" and "Board" class. First class create logic of turn swaps, saved all pieces and create setup settings of whole game. Second class implement all staff for board and cells.

## Flags

### Game

* isChechireChess (boolean) -- check is game must be played with chechire's rules

### Cells
* isLeft (boolean) - control on which side is presented that square
* isBlack (boolean) - control colour of square

***

* lighttedCell -- create dot on square for move (Not add this flag without adding event listener)
* lighttedCell_casteling -- create dot on square and adding castling event listener (Not add this flag without adding event listener)
* lighttedCell_eat -- create dot on square and add eating possibility (Not add this flag without adding event listener)

P.S in game used last three flags are CSS classes they're primary decorative, but sometimes used for logic 

### Pieces

* isMoved (boolean) -- contain is piece moved or not (used only for king and rock for casting purpose)


