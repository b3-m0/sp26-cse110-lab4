# Answers

## Part 1

1. Line 9 prints: `values added: 20`.
2. Line 13 prints: `final result: 20`.
3. You should not use var because it saves the variable throughout the entire
function `sumValues`. This can result in unintended access to the variable
outside of the block it was supposed to stay in. Additionally, this could cause
harm and overwrite a variable instead of creating a separate one.
4. Line 9 prints: `values added: 20`.
5. Line 13 returns an error. The variable result is declared inside of the if
statement. Since line 13 is outside of the if statement, the variable would not
be saved and so line 13 would be trying to grab a variable that does not exist.
6. There would be an error thrown before line 9. Line 7 tries to assign a new value
to result, but it was already declared a constant with the value 0. So, when it
is reassigned in line 7, an error will be thrown.
7. Since the only way that line 13 is reached is if the 'if' statement is true 
(as in, if `add` was false then the function would simply return), it will never 
be reached for the same reason as #6.

## Part 2

1. Line 12 will print out 3. It prints the last value of i, which is the value
which ends the for loop. This will be the length of `prices`, which in this case
is 3.
2. Line 13 will print 150. It will return the last calculated discounted value of
the last value in `prices`, which will be 300*(1-.50), which is equal to 150.
3. Line 14 will also print 150. finalPrice is a variable intentionally declared
outside of the for-loop, but line 14 will return the last value to overwrite finalPrice,
which will be the final price of the last price in `prices`.
4. The function returns `[50,100,150]`. This is the list that contains the discounted
values of the original prices `100,200,300` at a 50% discount. Each new price was
calculated and pushed to the list in the for loop.
5. Line 12 will throw an error because `i` was defined only for the for-loop.
6. Line 13 will throw an error for the same reasons as #5. `discountedPrice` was
defined in the for-loop, so it is block-scoped to the loop body.
7. Line 14 will print 150. finalPrice is a variable intentionally declared
outside of the for-loop, so it will still be accessible even outside of the
for-loop, but line 14 will return the last value to overwrite finalPrice, which
will be the final discounted price of the last price in `prices`.
8. The function will return `[50,100,150]`. The returned list was declared outside
of the for-loop, so any manipulations to it will be saved and can still be returned
at the end of the function.
9. Line 11 will throw an error because `i` was defined only for the for-loop.
10. Line 12 will print 3. `length` was defined as a constant outside of the for-loop
to be equal to the length of `prices`, which in this case is 3. There is no
illegal manipulation to `length`, so line 12 will just print 3.
11. The function will return `[50,100,150]`. This is the most secure version of
this function, as the length and array are protected from being overwritten/reassigned.
