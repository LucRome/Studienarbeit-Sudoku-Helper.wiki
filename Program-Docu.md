*Notes regarding the Program*

# Sudoku
- Base Classes used to implement the Sudoku Field
## Sudoku
- Class representing a Sudoku Field
- Orientation:
    - Fields:
```
 y = row
 ^
0|
 |
8|
-|--------> x = column
  0      8 
```
        - Access: `fields[column][row]`

   - Blocks:
```
^ 0 1 2
| 3 4 5
| 6 7 8
|------>
```
    - Fields inside the Block:
```
^ 0 1 2
| 3 4 5
| 6 7 8
|------>
```