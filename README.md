# GraphNav-Visualizer
The project "GraphNav Visualizer" is developed in C++ language which demonstrates the working of shortest path algorithms such as Dijkstra’s Algorithm and A* Search Algorithm.
The application is built using a menu-driven approach where the user can select an option to perform various operations like setting start and end points, adding obstacles, running algorithms, and resetting the grid.
The system visually simulates how nodes are explored and how the shortest path is constructed in a grid-based environment.
Implementation

The project is implemented using Object-Oriented Programming (OOP) concepts, classes, and STL containers.

The following classes are used:

1️ Node Class:
The Node structure stores:
Row and Column position
gCost (distance from start)
hCost (heuristic value)
Wall status
Visited status
Parent pointer for path reconstruction

2️. Grid Class:
The Grid class manages:
Grid creation
Valid cell checking
Wall placement and removal
Reset functionality
Console visualization

3️. AlgorithmVisualizer Class:
This class handles:
Execution of Dijkstra’s algorithm
Execution of A* algorithm
Heuristic calculation (Manhattan distance)
Path reconstruction

Functions Implemented

Set Start:
This function allows the user to select a starting node in the grid.

Set End:
This function allows the user to select a destination node.

Add Wall:
This function places an obstacle in the grid which blocks the path.

Remove Wall:
This function removes an obstacle from the grid.

Run Dijkstra:
This function executes Dijkstra’s algorithm to compute the shortest path from start to end. The algorithm explores nodes based on minimum distance.

Run A*:
This function executes A* search using a heuristic function to guide the search efficiently toward the destination.

Reset Grid:
This function resets the grid by clearing walls, visited nodes, costs, and parent references, restoring the initial state.

Exit:
This function allows the user to terminate the application.

Conclusion:
The project "GraphNav Visualizer" is developed to demonstrate shortest path algorithms in a grid-based environment using real-time visualization.
It helps in understanding graph traversal, heuristic optimization, and path reconstruction techniques.
The project can be further extended by:
Adding diagonal movement
Supporting weighted graphs
Implementing GUI-based visualization
Comparing performance metrics of different algorithms
