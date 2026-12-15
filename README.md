# Stack (C++)

A fixed-capacity stack built on a dynamic array, written as a class template.

## Operations

| Method | What it does |
|---|---|
| `push(x)` | Adds an item on top (checks for overflow) |
| `pop()` | Removes the top item (checks for underflow) |
| `print()` | Prints the stack from top to bottom |
| `size()` | Number of items |

## Files

- `stack.h`: the `stack<type>` template
- `main.cpp`: a short demo

## Build

Open `StackOp.sln` in Visual Studio, or:

```bash
g++ -std=c++17 main.cpp -o stack && ./stack
```
