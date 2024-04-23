# Project Goal

The goal of the project was to fulfill the requirements given by the following assignment:

> Considering a system with five processes P0 through P4 and three resources of type A, B, C. Resource type A has 10 instances, B has 5 instances and type C has 7 instances. Implement the Banker’s algorithm to answer the following question：Is the system in a safe state? If Yes, then what is the safe sequence? Your code should print out the safe sequence if the system is safe.

This was to be done in either C or C++ and to be executable on a Linux machine. 

# Project Overview 

The project consists of three files.

## state.hpp

This file defines the state structure used to hold the input resource-allocation state and includes the headers of the two main functions used within the program: tableInput() and safetyAlgorithm().

The state structure includes three internal data structures. The definitions for these structures were obtained from the book "Operating System Concepts - 9th Edition" by Abraham Silberschatz. 
- ```available``` : Vector that holds the number of available resources. If available[j] = k, there are k instances of resource Rj available.
- ```max``` : Matrix that defines the maximum demand of each process. If max[i][j] = k, then process Pi may request at most k instances of resource type Rj.
- ```allocation``` : Matrix that defines the number of resources of each type currently allocated to each process. If allocation[i][j] = k, then process Pi is currently allocated k instances of resource type Rj.
- ```need``` : Matrix that indicates the remaining resources needs of each process. If need[i][j] = k, then process Pi may need k more instances of resource type Rj to complete its task. 

The function tableInput() is designated to output a state structure based on the name of the input file, while the safetyAlgorithm() function returns a true or false value based on if the state structure given to it is safe (on top of printing its conclusion to the user). 

## state.cpp

This file defines two functions: ```tableInput()``` and ```safetyAlgorithm()```.

### tableInput()
This function takes the file input by the user and utilizes the information within it to create and return a state structure containing information on the resource-allocation state of the system. To do so, it follows the following steps:
1. Creates a state object ```current``` to eventually hold the resource-allocation state described within the file. 
2. Opens a input-file stream for the file provided by the user. 
3. Creates a string ```token``` to hold each token within the file and a vector ```currentRow``` to hold the current row of numbers within the data structures.
4. Utilizing the format of the input file, looks through the file and fills the allocation matrix, the max matrix, and the available vector within ```current```. 
5. From the information obtained about the maximum matrix and allocation matrix, fills the need matrix in ```current```.
6. Closes the file-input stream and returns ```current```. 

### safetyAlgorithm()




## bankersAlgorithm.cpp


# Full Execution Example


# Project Acomplishments




