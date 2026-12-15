---
layout: default
title: HTML Parser and Web Crawler
---

[Back to Portfolio](./)

HTML Parser and Web Crawler
===========================

-   **Class:** CSCI 315
-   **Grade:** [Private — see course portfolio](https://github.com/YS-25/senior-portfolio/blob/main/project1.md)
-   **Language(s):** C++
-   **Source Code Repository:** [csci315-html-parser](https://github.com/YS-25/csci315-html-parser)  
    (Private repository; access is limited to authorized collaborators.)
-   **GitHub Release:** [Version 1.0.0](https://github.com/YS-25/csci315-html-parser/releases/tag/v1.0.0) (Linux x86_64 executable, private)

## Project description

This project checks HTML tags and counts the other local pages that can be reached through links.

## How to compile and run the program

Run these commands from the project folder on Linux with g++ installed.

```bash
g++ -std=c++23 -O2 src/*.cpp -o html-test
./html-test pages/index.html pages/unbalanced1.html pages/unbalanced2.html pages/csu.html pages/theend.html
```

## UI Design

This is a command-line program. The user runs it from a terminal. The program reads the input for the selected test and prints its results.

The figures show actual terminal output recorded during testing.

![Fig. 1](images/project1-fig1.png)  
Fig. 1. Example pages with balanced and unbalanced tags and visit counts.

![Fig. 2](images/project1-fig2.png)  
Fig. 2. Results for all supplied HTML test pages.

## How the program works

A linked queue stores parsed tags. A linked stack matches opening and closing tags. A second queue explores linked pages, and a list of visited file names prevents repeated visits. The program prints whether each page is balanced and how many other pages can be reached. It is a local-file crawler for the course test format, not a full web browser.

## Additional Considerations

The program works with the supplied local HTML test files, not live web pages. See the private repository for the full test cases.

[Back to Portfolio](./)
