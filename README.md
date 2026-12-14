# Pac-Man-Game-32-bit-Assembly-Language-MASM-
A classic Pac-Man game developed in 32-bit x86 Assembly Language using MASM and Irvine32. Features include BFS-based ghost AI, multiple levels, power-ups, bonus fruit, difficulty settings, a lives system, and a Top-5 leaderboard.



## Project Overview

This project is a console-based implementation of the classic Pac-Man arcade game, developed using **32-bit x86 Assembly Language (MASM)** and the **Irvine32 library**.

The project was developed as part of the Computer Organization and Assembly Language (COAL) course. Its main purpose is to apply assembly language concepts in a practical project by creating an interactive game with multiple levels, intelligent ghost movement, scoring, and file handling.

## Game Description

The game is played inside a 15 × 20 ASCII maze. The player controls Pac-Man using the **W, A, S, and D keys** to move around the maze and collect all the pellets.

The player must complete each level within the 90-second time limit while avoiding three ghosts. The game includes different challenges and features to make the gameplay more interesting.

## Features

- **Maze Navigation:** Move Pac-Man through a 15 × 20 maze.
- **Ghost AI:** Three ghosts use the Breadth-First Search (BFS) algorithm for pathfinding.
- **Ghost Personalities:** Each ghost follows its own targeting strategy.
- **Power Pellets:** Temporarily frighten ghosts and allow Pac-Man to earn bonus points.
- **Bonus Fruit:** Collect randomly appearing fruit for additional points.
- **Difficulty Levels:** Choose between three difficulty settings that affect ghost speed.
- **Lives System:** Get multiple chances to complete the game.
- **Multiple Levels:** Play through three consecutive levels.
- **Countdown Timer:** Complete each level within 90 seconds.
- **Scoring System:** Earn points by collecting pellets, power-ups, and bonus fruit.
- **Top-5 Leaderboard:** Save player names and scores in a file to maintain high scores.

## Technologies Used

- 32-bit x86 Assembly Language
- Microsoft Macro Assembler (MASM)
- Irvine32 Library
- Microsoft Visual Studio
- Windows Operating System

## Assembly Language Concepts Used

This project demonstrates the practical use of:

- Registers and memory addressing
- Stack operations
- Procedures and parameter passing
- Conditional and unconditional jumps
- Loops and string instructions
- Arrays and structures
- Macros
- Multiple source files
- PUBLIC and EXTERN declarations
- File handling and persistent data storage

## Project Structure

The project is organised into multiple source files to keep different game components separate and manageable.

- **Maze Module:** Handles maze layout, movement, and pellet management.
- **Ghost AI Module:** Controls ghost movement and BFS pathfinding.
- **Special Features Module:** Manages power pellets and bonus fruit.
- **Difficulty Module:** Handles difficulty settings and ghost speed.
- **Leaderboard Module:** Stores and manages the Top-5 player scores.
- **Shared Include File:** Contains common declarations, constants, and shared data.

## How to Run

1. Download or clone this repository.
2. Open the project in Microsoft Visual Studio.
3. Make sure MASM and the Irvine32 library are properly configured.
4. Build the project using the appropriate 32-bit configuration.
5. Run the generated executable.
6. Follow the on-screen instructions to start playing.

## Controls

| Key | Action |
|---|---|
| W | Move Up |
| A | Move Left |
| S | Move Down |
| D | Move Right |

## Project Objective

The main objective of this project is to demonstrate how fundamental assembly language concepts can be combined to develop a complete and interactive game. It also provides practical experience with algorithm implementation, modular programming, memory management, and file operations.

## Course Information

**Course:** Computer Organization and Assembly Language (COAL)  
**Project:** Pac-Man Game  
**Language:** 32-bit x86 Assembly Language  
**Assembler:** MASM  
**Library:** Irvine32  

## Conclusion

This project demonstrates that assembly language can be used to develop more than just basic programming exercises. By implementing Pac-Man, we explored how different low-level programming concepts work together to create an interactive game with intelligent enemies, multiple features, and persistent score storage.
