---
layout: default
title: Minimum Overlap Problem
---

[Back to Portfolio](./)

Minimum Overlap Problem
=======================

-   **Class:** CSCI 315
-   **Grade:** [Private — see course portfolio](https://github.com/YS-25/senior-portfolio/blob/main/project2.md)
-   **Language(s):** C++
-   **Source Code Repository:** [csci315-minimum-overlap](https://github.com/YS-25/csci315-minimum-overlap)  
    (Private repository; access is limited to authorized collaborators.)
-   **GitHub Release:** [Version 1.0.0](https://github.com/YS-25/csci315-minimum-overlap/releases/tag/v1.0.0) (Linux x86_64 executable, private)

## Project description

This project finds the minimum total number of elements in a selection of groups that covers a given list of elements.

## How to compile and run the program

Run these commands from the project folder on Linux with g++ installed.

```bash
g++ -std=c++23 -O2 src/*.cpp -o min-overlap-test
./min-overlap-test data/simple.set yes "1 2 3 4" "0 1 2 3" "0 2 4" "1 2 2 3" "4 0" "4 4"
```

## UI Design

This is a command-line program. The user runs it from a terminal. The program reads the input for the selected test and prints its results.

The figures show actual terminal output recorded during testing.

![Fig. 1](images/project2-fig1.png)  
Fig. 1. Minimum costs and measured times for the supplied simple test cases.

![Fig. 2](images/project2-fig2.png)  
Fig. 2. DNE for an element that cannot be covered.

## How the program works

The program reads groups from a file and removes groups that do not overlap the requested cover. It recursively tries groups, removes covered elements, and tracks the lowest total cost. It skips branches that cannot improve the best cost. If no cover is found, the program prints DNE. It also records execution times.

## Additional Considerations

The program also reports execution times. Results and timing can vary with the input and computer.

[Back to Portfolio](./)
