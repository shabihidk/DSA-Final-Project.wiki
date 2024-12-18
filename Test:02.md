
## Maze Game Update: From Basic Movement to Enhanced Game Features

### Overview of the Changes:
This update marks a significant improvement in the **Maze Game**. Originally, the game featured simple player movement within a pre-defined maze. However, several new features have been added to enhance gameplay, including a timer, leaderboard system, goal mechanism, and a more interactive user interface.

### Key Features Introduced:

1. **Player Movement & Maze Navigation:**
   - The player can move through the maze with arrow keys.
   - Movement is limited by the maze's walls, preventing the player from moving through obstacles.

2. **Goal Mechanism:**
   - The player must reach a designated goal (finish line) to win the game.
   - The goal is placed at the bottom-right corner of the maze.
   - When the player reaches the goal, the game ends and a "win screen" is displayed.

3. **Timer System:**
   - A timer is displayed in the top-left corner to track the player's time to reach the goal.
   - The timer starts when the game begins and stops when the player reaches the goal.

4. **Leaderboard System:**
   - Players can save their name and time after completing the maze.
   - A leaderboard is shown after the player wins, listing players' names and their best times.
   - Leaderboard data is saved to and loaded from an external file (`leaderboard.txt`), allowing persistence across sessions.

5. **Start Screen:**
   - A start screen is introduced with the title of the game and an option to begin playing by pressing "ENTER".
   - After completing the maze, players are prompted to enter their name to record their score.

6. **Retry Button:**
   - After viewing the leaderboard, players can click on a "Retry" button to restart the game and try to improve their time.

7. **Game Reset Functionality:**
   - A reset function is added to clear the player's progress and reset the game state, including the player's position, timer, and game status.

### Game Mechanics:

- **Maze Structure:** 
  The maze layout is now loaded dynamically from an external file (`map.txt`), allowing for easy modification of the maze without changing the code.
  
- **Goal Area:** 
  The goal is represented by a red-colored block, which the player must reach in order to win the game.

- **Player Representation:** 
  The player is represented by a blue circle that moves within the maze, and the movement is handled with arrow keys.

- **Leaderboard Sorting:** 
  Players are listed on the leaderboard based on the time it took them to complete the maze, with the fastest times listed at the top.

### Technical Changes:

- **File Handling:**
  - The game now saves and loads player scores from an external text file (`leaderboard.txt`).
  - The maze itself is loaded from a separate `map.txt` file.

- **Rendering Updates:**
  - The game window is rendered with a background color and UI elements, including the leaderboard and retry button.
  - A transparent overlay is displayed when the game is won, showing the player's time and a prompt to enter their name.

### Roadmap:

- **Future Enhancements:**
  - Potential for adding additional maze levels or random maze generation.
  - More complex game mechanics like power-ups or obstacles.
  - Integration of sound effects and music for a more immersive experience.
  - Adding a multiplayer feature for competitive play.

---

### Screenshots of New Features:

1. **Start Screen:**
   - A welcome screen with the title and a prompt to begin the game.
   
![image](https://github.com/user-attachments/assets/5b8d0e4e-2284-424d-997e-f5c208e611c7)

   

2. **Maze Gameplay:**
   - The player navigating through the maze.
   
![image](https://github.com/user-attachments/assets/82609a62-bce1-42f2-81f3-3a1a950cecb7)


3. **Win Screen:**
   - A screen displaying "YOU WON!" along with the timer and a prompt for entering the player's name.
   
![image](https://github.com/user-attachments/assets/f1e36234-edf4-475a-9c1a-1161260a43bb)

4. **Leaderboard:**
   - A leaderboard showing the top players and their completion times.
   
![image](https://github.com/user-attachments/assets/6f2763db-4aa0-45f6-97e9-649959dde0b6)

---

### How to Play:

1. **Starting the Game:**
   - Press "ENTER" to begin the game.

2. **Navigating the Maze:**
   - Use the arrow keys to move through the maze.

3. **Winning the Game:**
   - Reach the goal area (the red block) to win the game.

4. **Viewing the Leaderboard:**
   - After winning, view the leaderboard and enter your name to record your time.

5. **Retrying the Game:**
   - After viewing the leaderboard, you can click on the "Retry" button to restart the game and try to improve your time.

---

### Conclusion:

With this update, the **Maze Game** has evolved from a simple maze navigation game to a more complex and interactive experience. Players can now track their performance, compete for the best time, and retry the maze for better results. This project serves as a great foundation for more advanced game development and can be extended with even more features in the future.



