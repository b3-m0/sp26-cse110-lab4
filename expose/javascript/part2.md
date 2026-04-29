# Part 2

## Data Types

A. `student.name`
B. `student['Grad Year']`
C. `student.greeting()`
D. `student['Favorite Teacher].name`
E. `student.courseLoad[0]`

## Basic Operators & Type Conversion

13. Arithmetic  
`32`. The + operator converts 2 to a string and concatenates.
`1`. The - has no string behavior so it converts 3 to an int and subtracts.
`3`. null is converted to 0 in a numerial context.
`3null`. null is converted to the string 'null' because 3 is a string.
`4`. true is converted to 1 and addition is performed.
`0`. Both convert to the number 0, respectively.
`3undefined`. undefined is converted into the string 'undefined' and concatenation occurs.
`NaN`. '3' is converted to 3 and undefined is converted to NaN. 3 - NaN = NaN.
14. Comparison  
`true`. '2' is converted to the numbere 2. 2 > 1.
`false`. Alphabetically, 2 comes before 1.
`true`. They are loosely equal, converting '2' to 2.
`false`. Strict equality performs no type conversion. 2 is a number and '2' is a string.
`false`. true converts to 1. 1 is not equal to 2.
`true`. Any non-zero number is 2, so Boolean(2) returns true. true === true.
15. == is loose equality which performs type conversion before comparison. === is
strict equality, comparing both value and type.
17. The result is `[2,4,6]`. inside modifyArray, the loop runs 3 times, pushing the
modified 1, then 2, then 3 to newArr.
19. The output is 1, 4, 3, 2, each printed in separate lines.
