# Facility Location Optimization

## Overview
This project focuses on selecting optimal locations for new stores within a retail chain across a city. The goal is to minimize overall operational costs and customer travel distances while improving accessibility and resource utilization.

The model considers store setup costs, distances between stores and customers, the available budget, and the maximum service radius.

## Project Objectives
- Minimize store setup costs and customer travel distances.
- Improve customer coverage and store accessibility.
- Select store locations while staying within the available budget.
- Compare exact and approximate optimization methods.

## Optimization Methods

### 1. Integer Linear Programming (ILP)
I used Integer Linear Programming to find optimal solutions for the facility location problem.

The model uses binary decision variables to determine:
- Whether a store is opened at a specific location.
- Whether a customer is served by a particular store.

The objective is to minimize the total store setup and transportation costs while satisfying the following constraints:
- Total store setup costs must not exceed the available budget.
- Each customer must be served by at least one store within the defined service radius.
- A store can only serve a customer if it is open and within the maximum service distance.
- All decision variables are binary.

The ILP model was formulated using Pyomo and solved using the CBC solver.

### 2. Genetic Algorithm (GA)
I used a Genetic Algorithm to find approximate solutions to the facility location problem, aiming to maximize customer coverage while minimizing costs and staying within the available budget.

The algorithm includes:
- **Tournament Selection:** Selects individuals based on their fitness values.
- **Uniform Crossover:** Exchanges genes between individuals to generate new solutions.
- **Bit-Flip Mutation:** Randomly changes selected genes to introduce diversity.

The algorithm was implemented using the DEAP library, with penalties applied to solutions that exceed the budget.

## Evaluation Metrics
I evaluated and compared both methods using:
- Execution Time
- Number of Stores Opened
- Customers Served Ratio

I also examined their performance under different budget levels and service radii.

## Technologies
- Python
- Pyomo
- CBC Solver
- DEAP
- Pandas
- Matplotlib

## Conclusion
The comparison showed different strengths for each method. ILP provides optimal solutions but may require more computational time as problem size increases. GA offers faster and more flexible approximate solutions but does not guarantee finding the optimal solution.

The choice of method depends on the problem size, required accuracy, and available computational resources.
