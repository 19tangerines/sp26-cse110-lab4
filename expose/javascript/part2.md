1. line 12 will print 3, becus i will increment 0, 1, 2, and then 3, which will then terminate the loop. it will be able to print i because i is declared with var, which means it's not block-scoped. 
2. it prints 150, which is the discountedPrice of the last prices[i] that was calculated. (300 * 1-0.5 = 150). discountedPrice is able to be printed because it is declared with var, which allows it to be accessed outside of the block it were declared in.
3. it will print 150 as well, which is the finalPrice of the last array item that was calculated. this is allowed to be printed because it is declared with var and is therefore accessible anywhere in this function scope. 
4. this function returns the array [50, 100, 150]. This is because it takes the input array prices, multiplies it by the discount, rounds it (to two decimal places) and adds it to the discounted array. 
5. line 12 will throw an error, because now that i is declared with let, it is only accessible within the loop, and cannot be accessed outside of it.
6. line 13 will now also throw an error, because now that discountedPrice is declared with let *within* a block, it is only accessible from within that block and cannot be printed by the console log line which is outside of it.
7. line 14 will actually print as usual, because although finalPrice was declared with let, it was declared outside of the for loop, and can therefore be accessed by this line. 
8. This function will return the same thing. As far as functionality goes, this program will still run correctly and return [50, 100, 150].
9. line 11 will throw an error, because it is declared with let, and is block-scoped, so it can't be accessed outside of the loop
10. line 12 will print 3, since it is declared outside of the loop and no illegal modifications were attempted. 
11. the function returns the same stuff, an array [50, 100, 150].
12. notations:
    1.  student.name
    2.  student['Grad Year']
    3.  student.greeting()
    4.  student['Favorite Teacher'].name
    5.  student.courseLoad[0]
13. arithmetic:
    1.  output: '32'. This is because 2 was literally converted to it's string representation, then concatenated.
    2.  output: 1 . In this case, 3 was converted to it's numerical equivalent and 2 was subtracted from that. (subtract forces numeric conversion)
    3.  output: 3 . null was treated as 0. 
    4.  output: '3null'. null was converted to a string and concatenated. 
    5.  output: 4 . this is because true was treated as 1 and added to 3. 
    6.  output: 0 . false was treated as 0, null as well. 
    7.  output: '3undefined'. undefined was converted to a string.
    8.  output: NaN. undefined became NaN, which caused the entire thing to be NaN.
14. comparison:
    1.  output: true. this is because 2 was converted to a number, which is bigger than 1.
    2.  output: false. both are strings, so compared lexicographically, and 1 is less than 2. 
    3.  output: true. converted '2' to 2. 
    4.  output: false. === checks type as well, and they are different types. 
    5.  output: false. true converts to 1, and 1 does not equal 2. 
    6.  output: true. Boolean(2) = true, and true is the same type and value as true. 
15. == is loose equality, converting types if needed. === is strict equality, checking both value and type to be equal. 
16. [here](part2-question16.js)
17. the function returns [2, 4, 6]. this is because modifyArray takes the array [1, 2, 3] and for each item in it, calls doSomething on it, which returns the number * 2. thus, the function returns an array of the original content * 2. 
18. [here](part2-question18.js)
19. the output is 1, 4, 3, 2. This is because the other stuff runs first (1 and 4), and then the setTimeout with 0 runs (3) and then finally the setTimeout with 1000 ms delay runs (2). 
20. 