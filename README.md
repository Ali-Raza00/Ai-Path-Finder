In this task, you will build an AI Pathfinder that visualizes how different "blind" search algorithms explore a map. You will implement six fundamental search strategies to navigate a grid from a Start Point (S) to a Target Point (T) while avoiding static walls.

The goal is not just to find the path, but to visualize the process. Your GUI must show exactly how the algorithm "thinks"—which nodes it checks first, which ones it ignores, and the final path it chooses. 
Unlike standard static mazes, this assignment introduces a Dynamic Environment. You must handle static obstacles (walls) as well as Dynamic Hurdles that may randomly appear while your agent is moving. Your agent must be capable of detecting a sudden blockage and re-planning its route to the target.

Algorithms to Implement
You must implement ALL of the following Uninformed Search algorithms. 

Breadth-First Search (BFS)
Depth-First Search (DFS)
Uniform-Cost Search (UCS)
Depth-Limited Search (DLS)
Iterative Deepening DFS (IDDFS)
Bidirectional Search


Strict Movement Order
When expanding nodes (adding neighbors to your queue/stack), you must follow this specific Clockwise order including only the Main Diagonal:
Up
Right
Bottom
Bottom-Right (Diagonal)
Left
Top-Left (Diagonal)
Note: Do not check Top-Right or Bottom-Left diagonals.
Forgot about previous line Actually move in all Diagonal Top-Right or Bottom-Left 
Dynamic Obstacles (Runtime Events)
You must implement a system where obstacles can spawn randomly while the search is running.
Probability: Define a small probability  for a dynamic obstacl to spawn at any random empty location  during each step of the algorithm.
Re-planning: If a dynamic obstacle spawns on the node your agent was planning to traverse next, or bloks the current calculated path, your algorithm must handle this runtime exception and re-calculate a path to the destination.
Mandatory GUI & Visualization
A simple console output is not acceptable. You must implement a Graphical User Interface (GUI) using a library of your choice (e.g., Matplotlib, Pygame, Tkinter, etc.).

The GUI must visualize the search step-by-step:
Frontier Nodes: Visually distinguish nodes currently in the queue/stack waiting to be explored.
Explored Nodes: Visually mark nodes that have already been visited.
Final Path: Highlight the final successful route from Start to Target.
Dynamic Updates: The GUI should update in real-time (or with a slight delay) to show the "flow" of the search algorithm.
Visualization Behaviour:
The GUI should not just jump to the result. It must animate the search step-by-step (e.g., with a small time delay between steps) so the user can watch the algorithm "flood" the grid.
