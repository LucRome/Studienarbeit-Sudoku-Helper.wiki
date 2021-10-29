*Notes regarding the Program*

# Sudoku
- Base Classes used to implement the Sudoku Field
## Sudoku
- Class representing a Sudoku Field
- Orientation:
    - Fields:
```
 y
 ^
0|
 |
8|
-|--------> x
  0      8 
```
        - Access: `fields[y][x]`

   - Blocks:
```
^ 0 1 2
| 3 4 5
| 6 7 8
|------>
```