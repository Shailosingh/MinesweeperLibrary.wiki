# Interaction Methods
This set of methods are designed as an interface to let the user interact with the board. These are the methods that should be hooked to your UI.

## Reset()
### Description:
This resets the entire board back to default values. Hook this to your reset button. In MS Minesweeper, that was the little yellow face up top.

## LeftClick(int row, int col)
### Description:
Handles left click events. Left clicks make visible hidden and unflagged squares. It will do nothing to other cell types
### Parameters:
int row: Row index selected

int col: Column index selected

## RightClick(int row, int col)
### Description:
Handles right-click events. Right clicks flag/unflag hidden squares and do nothing with invalid and invisible squares.
### Parameters:
int row: Row index selected

int col: Column index selected

## BothClickHoldDown(int row, int col)
### Description:
Handles holding down both left and right mouse button event. This will highlight all the hidden squares surrounding the square (row, col)
### Parameters:
int row: Row index selected

int col: Column index selected

## BothClickRelease(int row, int col)
### Description:
Handles releasing both left and right mouse button event. This will remove the highlight of every highlighted cell. If a visible cell was being held down and the number of bombs around the cell is equal to the number of flags, then click all the other cells around it.
### Parameters:
int row: Row index selected

int col: Column index selected

# Game Monitoring Methods
These methods are designed to act as a window into the board that allows the UI to view the size of the board, the remaining flags, whether the game is still running and even how the board looks like.

## GameIsWon()
### Description:
Checks if the user won the game.
### Returns:
True if the game was won, false if not

## GameIsLost()
### Description:
Checks if the user lost the game.
### Returns:
True if the game was lost, false if not

## GameStillRunning()
### Description:
Checks if the game is still running.
### Returns:
True if the game is still active, false if not

## BoardBeingHeldDown()
### Description:
Checks if a cell is being held down on the board
### Returns:
True if a cell is being held down, false otherwise

## GetNumberOfRows()
### Description:
Gets number of rows in board
### Returns:
Number of rows

## GetNumberOfCols()
### Description:
Gets number of columnsin board
### Returns:
Number of columns

## GetRemainingFlags()
### Description:
Gets the remaining number of flags. It will go into the negatives if user uses too many flags (false flagging safe cells)
### Returns:
Number of remaining flags

## CellVisualStatus(int row, int col)
### Description:
Gets a code that indicates the visual status of the specified cell. Anyone who uses this library is advised to use a dictionary or some other similar structure to map each code to the appropriate image on the cell.
### Parameters:
int row: Row index selected

int col: Column index selected
### Returns:
 -1: Invalid coordinate,

0-8: Number of mines around the cell (should display blank square if 0)

  9: Flagged,

 10: Highlighted,

 11: Mine (Will be displayed when the game is lost)

 12: Hidden cell

# Helper methods
These methods are available for the programmer to call with help writing their GUI.

## CoordinateIsValid(int row, int col)
### Description:
Checks if the given indices for row and column are valid for the grid.
### Parameters:
int row: Row index selected

int col: Column index selected
### Returns
True if the coordinate is valid, false if not