# Introduction
This page is the project's journal, the ideas and decisions made during the development can be found here

## Day 1
**2024-10-15**

After a [search](https://blog.logrocket.com/state-rust-gui-libraries/) it was decided that the GUI will be written in [slint](https://github.com/slint-ui/slint).
For the following reasons:
* Release Ready
* Wide Variety of platforms to deploy
* Unexplored Framework
* Liking for the way the UI is described

This project was inspired by the algorithm presented in [the largest programming class in the world](https://mathspp.com/blog/teaching-the-worlds-largest-programming-lesson).

### Main algorithm concept
* Create a list with all possible values for each square
* Fill all squares with only one possibility
* If there are only squares with multiple possibilities, pick the one with least possibilities
* Duplicate the board and assign which version with one of the possibilities
* Repeat until all squares are filled

### Data structure
Rust was selected to this project since it allows for being a modern, safer, low level language which should allow for very fast and memory efficient data representation and computation.

Board
***
The board is composed of 3x3 grids of 3x3 cells.
Which square must hold the following information:
* Values: 0-9 or empty
* Read-only

The board will be represented by an array of u16 with size of 81. For each value of the array there will the the following structure:
* Bit   0: Marks if empty
* Bit 1-9: Value of the cell
* Bit  10: Marks if read-only

Using a u16 with a representation of 1bit per value is more space consuming than using 4 bits to encode the values from 0-9 (0 if empty) but to manage possible values in each cell this choice is the most efficient since comparing all the cells in a row, column and grid with an OR will allow to calculate the possible values for any cell (24 operations, where all the bit with 0 are possible for that cell).

# Day 2
**2024-10-16**

In order to implement this system there should be created an UML User-Case Diagram