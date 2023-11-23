### Execution Flow:
1. Initialize with the graph and the initial solution.
2. Set the initial best neighbor as the current solution.
3. Iterate through different neighborhoods:
   - Explore swapping vertices and update the best neighbor if a better solution is found.
   - Explore applying the 2-opt heuristic and update the best neighbor if a better solution is found.
4. Return the best solution found during the exploration.

The `MetVND` class provides a versatile implementation of the Variable Neighborhood Descent heuristic, allowing for easy integration with different graph optimization problems by adjusting the graph representation and specific local search operations.

This `MetGrasp `class provides a modular and extensible implementation of the GRASP algorithm, allowing for easy adaptation to different combinatorial optimization problems by adjusting the graph representation and problem-specific functions.

## Format of the input file
You must provide the program an input file when executing it.

This input file must be a .txt with the following format:
* The first line must contain an integer number greater than zero.
* The rest of the lines must contain a set of integer numbers separated by spaces. The first of these lines must have as many numbers as the first line of the file specifies. Each line must have one number less than the previous one. The first number of these lines must be 0.

The program will read the input file and operate with its data.

## Execution example
The following image illustrates an example of the execution of the program.

![b1a6edb9-ccce-4fbe-86c8-a1c2e020c201](https://github.com/rrrguez/LDH-PrFinal/assets/72274516/60c6dbbc-7f90-4339-a0f1-0c9d4258b01f)
