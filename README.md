# Simple Unix Utilities in C

This repository contains simplified versions of common Unix utilities implemented in C.

## Utilities

- **pwd**: Prints the current working directory.
- **echo**: Prints the given arguments to stdout.
- **cp**: Copies a source file to a destination file.
- **mv**: Moves a source file to a destination file (tries `rename()`, falls back to copy+delete if needed).

## Compilation

Use `gcc` to compile each program:

```bash
gcc pwd.c -o pwd
gcc echo.c -o echo
gcc cp.c -o cp
gcc mv.c -o mv

