# mystringproject_b5
Developed a custom String Class in C++ using dynamic memory allocation.   Implemented string operations such as copy, concatenate, compare, reverse, and search.   Overloaded operators like `+`, `=`, `==`, `[]`, and stream operators.   Created custom functions to understand string manipulation and object-oriented programming concepts.
# My Own String Class in C++

## Project Description
This project implements a custom String Class in C++ using dynamic memory allocation. It performs string operations without directly using the built-in C++ string class. It also demonstrates operator overloading and object-oriented programming concepts.

## Features
- Default Constructor and Parameterized Constructor
- Copy Constructor and Assignment Operator
- Operator Overloading (`+`, `=`, `==`, `!=`, `<`, `>`, `[]`)
- String Length (`strlen`)
- String Copy (`strcpy`, `strncpy`)
- String Comparison (`strcmp`, `strncmp`)
- String Concatenation (`strcat`, `strncat`)
- String Reverse (`strrev`)
- Uppercase and Lowercase Conversion (`strupr`, `strlwr`)
- Character Search (`strchr`, `strrchr`)
- Substring Search (`strstr`)
- Input and Output Operators (`>>`, `<<`)

## Project Structure
```text
MyStringProject/
│
├── myString.h
├── string.cpp
└── main.cpp
```

## Technologies Used
- Programming Language: C++
- Concepts: Classes, Constructors, Destructors, Dynamic Memory Allocation, Operator Overloading, Friend Functions.

## How to Compile
Open the terminal in the project folder and execute:

```bash
g++ -std=c++11 main.cpp string.cpp -o project
```

## How to Run

For Windows:
```bash
project.exe
```

For Linux:
```bash
./project
```

## Learning Outcome
Through this project, I learned how to create a custom String Class, manage dynamic memory, overload operators, and implement common string manipulation functions in C++.
