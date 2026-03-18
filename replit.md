# Linear Data Structures Lab (C)

## Project Overview

An educational C programming laboratory focused on implementing Linear Data Structures (Lists and Stacks). Students implement exercises in `exercises.c` and test their solutions using the provided test suite.

## Project Structure

- `exercises.c` — Student work file (5 exercises to complete)
- `arraylist.c` / `arraylist.h` — ArrayList (TDA List) implementation
- `stack.h` — Stack TDA (wraps List operations)
- `test.c` — Test suite with 5 test cases
- `test.sh` — Build and run script (compiles, tests, logs, optionally pushes to GitHub)
- `log` — Auto-generated test log file

## Build & Run

The project uses `gcc` to compile:

```bash
gcc -g test.c -Wall -Werror -o a.out
```

To compile and run tests interactively:

```bash
bash test.sh
```

## Workflow

- **Start application**: Runs `bash test.sh` (console output)
  - Compiles `test.c` with gcc
  - Runs all 5 test cases
  - Logs results to `log`
  - Optionally pushes progress to GitHub

## Exercises

1. Create a List from an array
2. Sum elements in a List
3. Remove all occurrences of an element from a List
4. Copy a Stack
5. Check if parentheses in a string are balanced

## Technologies

- Language: C (GCC 14)
- Build: gcc with `-g -Wall -Werror`
- Tools: gdb for debugging runtime errors
- Version control: Git (tracks student progress)
