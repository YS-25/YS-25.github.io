---
layout: default
title: Maximum Flow Algorithm
---

[Back to Portfolio](./)

Maximum Flow Algorithm
======================

-   **Class:** CSCI 415
-   **Grade:** [Private — see course portfolio](https://github.com/YS-25/senior-portfolio/blob/main/project4.md)
-   **Language(s):** C++
-   **Source Code Repository:** [csci415-maximum-flow](https://github.com/YS-25/csci415-maximum-flow)  
    (Private repository; access is limited to authorized collaborators.)
-   **GitHub Release:** [Version 1.0.0](https://github.com/YS-25/csci415-maximum-flow/releases/tag/v1.0.0) (Linux x86_64 executable, private)

## Project description

This project finds the maximum flow from a starting city to a destination in a directed road network with capacity limits.

## How to compile and run the program

Run these commands from the project folder on Linux with g++ installed.

```bash
g++ -std=c++17 -O2 main.cpp -o maximum-flow
./maximum-flow < example.txt
```

## UI Design

This is a command-line program. The user runs it from a terminal. The program reads the input for the selected test and prints its results.

The figures show actual terminal output recorded during testing.

![Fig. 1](images/project4-fig1.png)  
Fig. 1. A four-city network with maximum flow 5.

![Fig. 2](images/project4-fig2.png)  
Fig. 2. A network with no path to the destination; maximum flow is 0.

## How the program works

The Edmonds-Karp algorithm uses breadth-first search (BFS) to find a path with remaining capacity. The program finds the smallest capacity along the path, adds it to the total flow, and updates forward and reverse residual capacities. It repeats until BFS cannot find another path. Input contains N, M, S, T, followed by M directed edges with capacities. The implementation uses vertex IDs from 1 to N, with N at most 50.

## Additional Considerations

If there is no path with remaining capacity from the source to the destination, the program stops. The disconnected test case returns 0.

[Back to Portfolio](./)
