# Project Goal

The goal of the project was to fulfill the requirements given by the following assignment:

> Considering a system with five processes P0 through P4 and three resources of type A, B, C. Resource type A has 10 instances, B has 5 instances and type C has 7 instances. Implement the Banker’s algorithm to answer the following question：Is the system in a safe state? If Yes, then what is the safe sequence? Your code should print out the safe sequence if the system is safe.

This was to be done in either C or C++ and to be executable on a Linux machine. 

# Project Overview 

The project consists of three files.

## state.hpp

This file defines the state structure used to hold the input resource-allocation state and includes the headers of the two main functions used within the program: tableInput() and safetyAlgorithm().

The state structure includes three internal data structures. 
- ```available```


