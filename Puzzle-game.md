# Introduction
The game consists of replayable puzzles of different difficulty levels. In each puzzle, a player has to form a whole image out of four pieces arranged in a 2x2 grid. The player can move a piece in the following ways:
* swap its position with a position of another piece using drag-and-drop
* rotate the piece by double-clicking on it

Each puzzle should be solved within 10 seconds and with the minimum number of moves. Puzzle's level indicates the minimum number of moves required to solve the puzzle. 

* Level 1 requires one swap.
* Level 2 requires one swap and one rotation.
* Level 3 requires two swaps and one rotation.
* Level 4 requires two swaps and two rotations.
* Level 5 requires two swaps and three rotations.
* Level 6 requires two swaps and four rotations.

With higher difficulty levels, players are more likely to exceed the time limit and/or exceed the minimum number moves by making erroneous moves.
 
![Puzzle game screenshot](http://bcogs.net/RAGEworkshop/gameScreenshots.jpg)

# Difficulty adaptation without the TwoA component
The game uses a simple heuristic to adapt its difficulty. If the player successfully solves a puzzle using the minimum number of moves then the next puzzle is one level higher than the current puzzle otherwise the next puzzle is one level lower.

# Difficulty adaptation with the TwoA component
