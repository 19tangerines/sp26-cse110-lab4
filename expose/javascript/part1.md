1. line 9 prints 20 (sum of 10 and 10).
2. line 13 also prints 20. 
3. no, because using var like this is technically allowed. it continues to exist outside the block in which it was declared.
4. you shouldn't use var because it can lead to messy code and leaking variables, where things declared within a certain block are accessible outside of it. This can be buggy, especially with growing complexity, making the code overall more confusing and difficult to modify and maintain. 
5. line 9 also prints 20. 
6. line 13 now throws an error, because result is now block scoped, and cannot be accessed outside the if {} it was declared in.
7. the program actually returns an error before it even gets to line 9, because line 7 attempts to reassign the value of result. Because result is a const now, its value cannot be changed, and the program throws an error.
8. same as above, the program will throw an error for line 7 before it even gets to this statement. as a note, because it has the same scope as let, there would be another error as well, as it is attempting to access a variable declared within a block scope. 