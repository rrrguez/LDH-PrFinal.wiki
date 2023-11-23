**Description: MetVND - Variable Neighborhood Descent Heuristic**

The `MetVND` class implements the Variable Neighborhood Descent (VND) heuristic for optimization problems on graphs. This heuristic is specifically designed to improve a given solution iteratively by exploring different neighborhoods. The class is tailored to work with graph optimization problems, such as the Traveling Salesman Problem (TSP).

### Key Components:

1. **Graph Representation:**
   - `grafo`: Represents the graph on which the optimization will be performed.

2. **Solution Under Optimization:**
   - `solConstruida`: The initially constructed solution that will be improved using the VND heuristic.

3. **Constructor:**
   - Initializes the class with the graph and the initial solution to be improved.

4. **`run` Method:**
   - The main method that executes the Variable Neighborhood Descent (VND) process.
   - Iteratively explores different neighborhoods, applying specific local search heuristics (swap and 2-opt).
   - Returns the best neighbor found during the exploration.

5. **`valorSol` Method:**
   - Calculates the value of a given solution by summing the weights of connecting edges between consecutive vertices, considering the closing edge.

6. **`explorarSwap` Method:**
   - Explores the neighborhood by swapping positions between two vertices in the solution.
   - Returns the best solution found through the swap operation.

7. **`explorarDoisOpt` Method:**
   - Explores the neighborhood using the 2-opt heuristic.
   - Returns the best solution found through the 2-opt operation.

8. **`swap` Method:**
   - Swaps the positions of two vertices in the given solution.
   - Returns the solution with the two vertices swapped.

9. **`doisOpt` Method:**
   - Applies the 2-opt heuristic to invert a segment of the given solution.
   - Returns the solution with the specified segment inverted.

10. **`inverterArray` Method:**
    - Inverts the order of elements in a given array.

