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
9|
-|--------> x
  0      9 
```
        - Access: `fields[y][x]`

   - Blocks:
```
^ 1 2 3
| 4 5 6
| 7 8 9
|------>
```