---
layout: default
title: Solving a Number Puzzle Using Recursion
---

[Back to Portfolio](./)

Solving a Number Puzzle Using Recursion
=======================================

-   **Class:** CSCI 415
-   **Grade:** [Private — see course portfolio](https://github.com/YS-25/senior-portfolio/blob/main/project3.md)
-   **Language(s):** C++
-   **Source Code Repository:** [csci415-number-puzzle](https://github.com/YS-25/csci415-number-puzzle)  
    (Private repository; access is limited to authorized collaborators.)
-   **GitHub Release:** [Version 1.0.0](https://github.com/YS-25/csci415-number-puzzle/releases/tag/v1.0.0) (Linux x86_64 executable, private)

## Project description

This project finds arrangements of the digits 1 through 9 that make the given arithmetic expression equal to 100.

## How to compile and run the program

Run these commands from the project folder on Linux with g++ installed.

```bash
g++ -std=c++17 -O2 main.cpp -o number-puzzle
./number-puzzle
```

## UI Design

This is a command-line program. The user runs it from a terminal. It does not require input from the user. It prints the solutions and the final counts.

The figures show actual terminal output recorded during testing.

![Fig. 1](images/project3-fig1.png)  
Fig. 1. First solutions printed by the recursive search.

![Fig. 2](images/project3-fig2.png)  
Fig. 2. Final solutions and the total counts reported by the program.

## How the program works

The program uses recursion to generate permutations. It swaps a digit into the current position, calls the function for the next position, and swaps the digits back. At a complete arrangement, it checks the equation using integer multiplication to avoid division rounding. It prints all valid arrangements and the total number checked.

## Additional Considerations

The search checks all 362,880 permutations of the nine digits. The test run reported 192 solutions.

[Back to Portfolio](./)
