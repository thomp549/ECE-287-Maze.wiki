# Maze Solver Program on DE1-SoC Board
### By David Bartolin and Bryce Thompson
## Overview

This project implements a maze program created using **Quartus** to connect **Verilog** to a FPGA (**DE1-SoC**) board. The program uses four buttons on the **DE1-SoC** board to control a character and display information on a computer monitor. A countdown timer appears on the LEDs of the board, and points are awarded dependent on how fast the maze is completed. Once the main level is completed you can use outside java code to randomize the maze. 

This project is a real-time maze navigation program created with Verilog and executed on a FPGA board. The objective is to navigate a hard coded maze within 6 minutes and get a high score. The board acts to control the moveable character and reset the maze. The purpose of the program is to challenge users in a fun and competitive way.

---

# Background Information
## Hardware Setup

- **Development Board**: DE1-SoC for computing and controls.
- **Inputs**: 
  - **Button Inputs**: Each of the four buttons on the board can be held to make the character move in a specific direction..
  - **Switches**: Used to reset maze.
- **Outputs**:
  - **VGA Display**: Shows the maze and character's position as well as points.
  - **LEDs**: Visual indicator of the countdown timer.


## System Components

### 1. Maze Representation
- The maze is represented as a 2D grid stored in memory.

### 2. Timer
- A countdown timer is implemented in Verilog, which starts when the player begins navigating the maze.
- The timer value is displayed on a 7-segment display.
- The timer decreases in real-time, and points are awarded based on the remaining time when the player reaches the end of the maze.
- The timer starts at six minutes.

### 3. Control Logic
- The player controls the character using the DE1-SoC's input buttons (up, down, left, right).
- The Verilog code processes these inputs and updates the character's position in the maze.
- The maze logic checks for collisions with walls to prevent movement into invalid cells by checking the mif file value.

### 4. Points System
- Points are awarded based on how quickly the player finishes the maze.
- A higher score is given if the player completes the maze faster, encouraging quicker solutions.
- Scores are displayed on 7-segment display after the maze is complete or after the time runs out.

### 5. Display Logic
- The maze is rendered on a screen using VGA output, showing the current position of the character and walls of the maze.
- As the player moves, the screen updates to reflect the new position of the character.
- The countdown timer is also shown on the 7-segment display.


## Quartus Development Environment

### 1. Quartus Setup
- **Quartus** is used to synthesize and implement the Verilog code onto the DE1-SoC board.
- The Verilog files are compiled, and the FPGA configuration is generated through the Quartus software.
- The FPGA configuration is uploaded to the DE1-SoC board via the USB-Blaster cable.

### 2. Programming the FPGA
- After successful compilation, the code and logic is downloaded to the DE1-SoC board.
- The program runs directly on the FPGA, where it interacts with the physical buttons, LEDs, and displays.

---

## Verilog Code

The core logic of this maze solver program is written in **Verilog**. The main components of the Verilog code include:

### 1. Maze Memory (RAM)
- The code loads a mif file with the maze information into the memory using altsyncram.
- The maze was encoded into the mif file using 1s and 0s for walls and open space.
- The player's location is stored using (x, y) coordinates.

### 2. Movement Controller
- Four moveable directions (up, down, left, and right).
- When a player attempts to move, the program looks for collision using the mif file and current location to determine if the next move is valid.

### 3. Timer
- Counts down from 6 minutes, displaying minutes, seconds, and milliseconds remaining.
- 

### 4. Score Calculation
- Calculated with minutes, seconds, and milliseconds remaining individually.
- The bigger the unit of time the more points.
- Uses binary multiplication and addition.

---

## Program Flow

1. **Start**:
   - The program starts when the player hits a button.
   - The timer begins its countdown from a set value (six minutes).

2. **Player Movement**:
   - The player uses the directional buttons to move the character through the maze.
   - The system checks if the next move is valid by using a mif file to check if the next pixel is valid.

3. **Finish**:
   - When the player reaches the exit of the maze, the timer stops, and the final time is recorded.
   - The score is calculated and displayed on the 7-segment display.

4. **Game Over**:
   - Once the player finishes the maze or runs out of time, the game ends.
   - The player can start a new round by flipping sw9 to on and pressing all four buttons at once.

---

## Features

- Real-time maze solving with user input.
- Countdown timer with points awarded based on time remaining.
- Interactive display using VGA output and 7-segment displays.
- Randomization aspects for finite mazes.


## Design
(Link for video)

### Improvements

- Upscale the maze to make it more visible and easier to navigate.
- Add more mazes
- 
-

---

## Conclusion

The maze program on the DE1-SoC board demonstrates the integration of Verilog-based hardware control, with interactive user input and display. The program uses real-time systems and score tracking to challenge the user to find quick solutions to mental hurdles, all implemented using FPGA hardware and the Quartus application. This was achieved using several files to connect ideas like player movement to the maze. 

---

## Citations

-
