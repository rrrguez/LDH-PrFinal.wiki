**Description: MetGrasp - Metaheuristic Algorithm Implementation**

The `MetGrasp` class is an implementation of the GRASP (Greedy Randomized Adaptive Search Procedure) metaheuristic algorithm in Java. This algorithm is designed for solving combinatorial optimization problems, particularly focusing on the Traveling Salesman Problem (TSP) or similar routing problems.

### Key Components:

1. **GRASP Parameters:**
   - `graspMax`: Maximum number of iterations for the GRASP algorithm.
   - `G`: Represents the graph on which the GRASP algorithm operates.
   - `alfa`: Parameter controlling the randomness in constructing random solutions.

2. **Logger:**
   - Utilizes the Java `Logger` class for displaying messages during the algorithm's execution.

3. **Constructor:**
   - Initializes the GRASP algorithm with the given graph, maximum iterations (`graspMax`), and the alpha parameter for constructing random solutions.

4. **`run` Method:**
   - The main method that executes the GRASP algorithm.
   - Iterates `graspMax` times, constructing random solutions and improving them using the Variable Neighborhood Descent (VND) method.
   - Tracks the best solution found.

5. **`construirSolucaoAleatoria` Method:**
   - Constructs a random solution for the graph.
   - Takes a starting vertex (`id`) and an alpha parameter (`alfa`) to control randomness.
   - Uses a list of candidate solutions, selecting them randomly based on weights.

6. **`inicializarCandidatos` Method:**
   - Initializes candidate solutions with their respective costs from a given starting vertex.
   - Utilizes a list of arrays to store costs and vertex identifiers.
   - Sorts candidates based on cost using lambda expressions.

7. **`valorSolucao` Method:**
   - Calculates the cost of a given solution by summing the weights of connecting edges between consecutive vertices.
   - Considers the closing edge connecting the last and first vertices in the solution.

8. **`escreverArray` Method:**
   - Prints a console representation of a solution (array of integers).
