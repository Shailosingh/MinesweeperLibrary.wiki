# Bringing in the library
To add the MinesweeperLibrary, simply search for it in the NuGet manager, installing and then type in your using statements:

`using MinesweeperLibrary;` 

# Getting Started
### Setting up the board
Every interaction with the game shall happen through simple uses of the public functions in the Board object, so first, you want to set up the board. That is done by taking the number of Rows and Columns you want for the board and the number of bombs to be placed on the board. Keep in mind that the bounds are 1<=rowCount<=50, 4<=colCount<=50 and 1<=bombNumber<=(rowCount*colCount-1). The inputs of the constructor should be ints and if they are out of their proper ranges, they will default to their min or max values respectively. The board is declared like below:

`Board gameBoard = new Board(rowCount, colCount, bombCount);`

### Interacting with the game
To allow your players to click the cells of the game in various ways, you use the public methods `LeftClick(int row, int col)`, `RightClick(int row, int col)`, `BothClickHoldDown(int row, int col)`, `BothClickRelease(int row, int col)`. Left and Right click methods are self-explanatory. The `BothClickHoldDown` should be called when the user holds both mouse buttons down on cell [row, col]. When this happens, `bool BoardBeingHeldDown()` will return true. As long as this is true, you should only allow your user to release the board using `BothClickRelease`. No left or right clicking should be allowed while clicks are being held down. The reset button of the minesweeper board should trigger the `Reset()` method. 

NOTE: The row and col values start at 0.

### Keeping the game running 
After every action is done by the user (left-click, right-click, double-button hold and reset), your game needs to check whether the game is still running, whether a cell is being held down (as described in the above paragraph) and the board should always be redrawn. To check whether the game is still running, the board has a public method called `bool GameStillRunning()`. This checks if the game is still running. When this method returns false, the game is over. When the game is over, check if the user has won or lost using the `bool GameIsLost()` or `bool GameIsWon()`. To redraw the board use the method `int CellVisualStatus(int row, int col)`. This takes in a coordinate for a cell and returns what type of cell it is through a specific integer code (These codes are specified in the method docs). In your game, a dictionary is recommended to be used to translate the integer codes into symbols/images to be displayed on your board. Call this method for every cell and then use its output to redraw each cell one at a time.

### Extras
At your discretion, it is advised to use the `bool CoordinateIsValid(int row, int col)` to ensure you are passing in valid coordinates into the board for the other methods. If you have programmed your GUI correctly, this shouldn't need to be used but, if you are making a console version of minesweeper or any other version where you feel like your user could input bad inputs, this is very useful.

Helpful methods for drawing the board are `int GetNumberOfCols()` and `int GetNumberOfRows()` as they give the sizes of the board. To let your user know how much flags left he should have, use `int GetRemainingFlags()`. 