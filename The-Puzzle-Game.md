#### Table of content
[Introduction](#introduction)  
[Difficulty adaptation without the TwoA component](#withoutTwoA)  
[Difficulty adaptation with the TwoA component](#withTwoA)  
--- [Assessment](#assessment)  
--- [Adaptation](#adaptation)  

# Introduction <a name="introduction"/>  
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

# Difficulty adaptation without the TwoA component <a name="withoutTwoA"/>  
The game uses a simple heuristic to adapt its difficulty. If the player successfully solves a puzzle using the minimum number of moves then the next puzzle is one level higher than the current puzzle otherwise the next puzzle is one level lower.

# Difficulty adaptation with the TwoA component <a name="withTwoA"/>  
TwoA can infer the correct order of difficulty levels without knowing anything about the levels.  
TwoA also allows more personalized and accurate adaption of difficulty to the player than the naive adaptation approach without TwoA.  

To achieve this, TwoA works in two simple and iterative steps. After each puzzle, the TwoA component assesses the player's performance and decides the level of the next puzzle.

## Assessment <a name="assessment"/>  
Given a puzzle with a level N, the game measures 
* whether the player was able to solve the puzzle within the N moves (0 or 1)
* the time spent to solve the puzzle (milliseconds)

Given these two measures, TwoA assesses 
* the skill rating of the player
* the difficulty rating of the level N

## Adaptation <a name="adaptation"/>  
Given the player's skill rating, TwoA selects a difficulty level where the player has a 75% chance of successfully solving the puzzle.