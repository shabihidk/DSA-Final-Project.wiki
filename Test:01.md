

### **Update: MazeBot Base Game Implementation with A* Pathfinding**

In this update, I have successfully implemented the core functionality of the **MazeBot** game using **Raylib**, including a fully navigable maze and the **A* pathfinding algorithm** for the bot to find its way from the start point to the endpoint.

#### **Key Features**:
- **Maze Generation**: The maze is now defined dynamically by reading a maze configuration from a text file, which populates the `maze` vector in the game. This allows for different maze configurations to be easily used without changing the core code.
- **A* Pathfinding**: The bot uses the **A* algorithm** to navigate the maze. The algorithm calculates the optimal path from the starting point to the goal, ensuring that the bot can find a solution to the maze efficiently.
- **Raylib Integration**: The game is built using **Raylib**, a lightweight and easy-to-use graphics library. It allows for smooth rendering, keyboard input handling, and other game mechanics. The game is optimized to run at **60 FPS**.
- **Maze Layout**: The maze is displayed as a grid, where each cell is represented by either a wall or a passage, and the bot's movements are tracked visually.
- **Bot Movement**: The bot follows the A* pathfinding solution and moves step-by-step along the path, which is visually shown on the screen.

#### **Why Raylib over SFML?**
- **Simplicity and Focus**: Raylib offers a more lightweight and simple interface for graphics and game development, which fits the needs of this project perfectly. SFML, while powerful, was not required for this small-scale project, as Raylib provides all the basic functionality needed, such as window handling, drawing shapes, and input management, with much less overhead.
- **Ease of Learning**: Raylib is also highly suitable for rapid prototyping and learning, which made it a good choice for this project. It has a clean and minimalist API, which allows me to focus more on the logic of the game rather than dealing with complex configurations and external dependencies.
- **Performance**: Raylib's performance and the fact that it is cross-platform allowed for efficient implementation on my system with minimal complications.

#### **Next Steps**:
- Continue optimizing the bot's behavior and pathfinding.
- Add features like random maze generation and difficulty levels.
- Implement user controls for the maze or user-defined start and goal positions.
  
I hope this update demonstrates the current state of the MazeBot game and why Raylib was chosen as the framework for this project.

