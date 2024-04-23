# Project Goal

The goal of the project was to fulfill the requirements given by the following assignment:

> Considering a system with five processes P0 through P4 and three resources of type A, B, C. Resource type A has 10 instances, B has 5 instances and type C has 7 instances. Implement the Banker’s algorithm to answer the following question：Is the system in a safe state? If Yes, then what is the safe sequence? Your code should print out the safe sequence if the system is safe.

This was to be done in either C or C++ and to be executable on a Linux machine. 

# Project Overview 

The project consists of three files. 

## state.hpp

This file defines the state structure used to hold the input resource-allocation state and includes the headers of the two main functions used within the program: tableInput() and safetyAlgorithm(). Additionally, any C++ headers used within this project are included at the top of this file. 

The state structure includes four internal data structures. The definitions for these structures were obtained from the book "Operating System Concepts - 9th Edition" by Abraham Silberschatz. 
- ```available``` : Vector that holds the number of available resources. If available[j] = k, there are k instances of resource Rj available.
- ```max``` : Matrix that defines the maximum demand of each process. If max[i][j] = k, then process Pi may request at most k instances of resource type Rj.
- ```allocation``` : Matrix that defines the number of resources of each type currently allocated to each process. If<br> allocation[i][j] = k, then process Pi is currently allocated k instances of resource type Rj.
- ```need``` : Matrix that indicates the remaining resource needs of each process. If need[i][j] = k, then process Pi may need k more instances of resource type Rj to complete its task. 

The function tableInput() is designated to output a state structure based on the name of the input file, while the safetyAlgorithm() function returns a true or false value based on if the state structure given to it is safe (on top of printing its conclusion to the user). 

## state.cpp

This file defines two functions: ```tableInput()``` and ```safetyAlgorithm()```.

### tableInput()

This function takes the file input by the user and utilizes the information within it to create and return a state structure containing information on the resource-allocation state of the system. To do so, it follows these steps:
1. Creates a state object ```current``` to eventually hold the resource-allocation state described within the file. 
2. Opens an input-file stream for a file based on the string provided by the user. 
3. Creates a string ```token``` to hold each token within the file and a vector ```currentRow``` to hold the current row of numbers within the data structures.
4. Utilizing the format of the input file, ```token```, and ```currentRow```, the function looks through the file and fills the allocation matrix, the max matrix, and the available vector within ```current```. 
5. From the information obtained about the maximum matrix and allocation matrix, the function fills the need matrix in ```current```.
6. Closes the file-input stream and returns ```current```. 

### safetyAlgorithm()

This function takes the state structure it was given as input and analyzes it using Banker's Algorithm to determine if it is safe. The function returns true if it is safe, prints that the system is in a safe state, and prints a possible safe sequence. If it is not safe, the function returns false and prints that the system is not in a safe state. To do so, the function follows these steps:
1. Sets n to the number of processes in the system and m to the number of resources in the system. These values are obtained from the size of the maximum matrix and the available vector within the ```current``` state).
2. Creates vector ```safeSequence``` to hold a possible safe sequence of the system.   
3. Initializes the ```work``` vector to equal the ```available``` vector and initializes the ```finish`` vector to be of size n and to contain all "false"s. 
4. Initialize a flag ```found``` to indicate if a valid process is found, ```seqNum``` to keep track of the current location within the safe sequence, and ```i``` to keep track of the current process being inspected. 
5. Follow Banker's Algorithm, setting needed values within ```finish``` to true. 
6. Return that the system is not in a safe state if there are any values within ```finish``` that are still false.
7. Return that the system is in a safe state and the possible safe sequence within ```safeSequence``` if the above does not occur.

The steps of Banker's Algorithm mentioned in step 6 include the following (obtained from the book "Operating System Concepts - 9th Edition" by Abraham Silberschatz):
1. Find an index i such that: ```finish[i] == false``` && ```Need[i] <= Work```. If no such i exists, go to step 3.
2. Compute the following: ```work = work + allocation[i]``` and ```finish[i] = true```. Go back to step 2.
3. Determine if the system is in a safe state by checking that ```finish[i] == true``` for all i. If this is not true, then the system is not in a safe state. 

## bankersAlgorithm.cpp

This file gets user input as needed and utilizes the functions and structures found within state.hpp and state.cpp. It does so using the following steps:
1. Create a string ```fileName``` to hold the name of the resource-allocation file input by the user.
2. Initialize a boolean ```exit``` to keep track of when the user wants to quit the program, and a character ```answer``` to hold the user's answer. 
3. Ask the user for the name of the resource-allocation file and store this into ```fileName```.
4. Call tableInput() using ```fileName``` as input and store the resulting state structure in ```current```.
5. Call safetyAlgorithm() using ```current``` as the input, which will print the output required by the user.
6. Check if the user wants to see if another resource-allocation state is safe. If so, repeat the while-loop. If not, break out of the while-loop by setting ```exit``` to true. 

# Answer to Project's Question

The following displays assignmentExample.txt, which holds the snapshot described within the assignment. It is formatted as required by the program.
```
0 1 0 ; 2 0 0 ; 3 0 2 ; 2 1 1 ; 0 0 2 ;
-
7 5 3 ; 3 2 2 ; 9 0 2 ; 2 2 2 ; 4 3 3 ;
-
3 3 2 ;
```

The following shows an example of the execution of the program using the above file as input.
```
[user@server Project2]$ ./bankersAlgorithm
Please enter the name of the file: stateTextFiles/assignmentExample.txt
--------
The system IS in a safe state!
The safe sequence: P1 P3 P4 P0 P2 
--------
Would you like to check another state? [y/n]: n
Exiting the program...
```

As shown by the output, we know that the system is in a safe state. One possible safe sequence is as follows: {P1,P3,P4,P0,P2}.

# Project Accomplishments

I chose to implement the project using C++ rather than C due to my greater familiarity with the former.

Although I had a basic understanding of Banker's Algorithm before working on this project, I didn't fully understand the actual algorithm or why it includes the steps that it does. After completing this assignment and working with the data structures involved in Banker's Algorithm, I have a much better understanding of each of its steps. I also feel that this project has strengthened my knowledge of why and how deadlocks can occur, along with what makes a resource-allocation state safe vs. unsafe. 






