### Decision Making in Java

Decision Making in programming is similar to decision making in real life. In programming also we face some situations where we want a certain block of code to be executed when some condition is fulfilled.
A programming language uses control statements to control the flow of execution of program based on certain conditions. These  are used to cause the flow of execution to advance and branch based on changes to the state of a program.
Java’s Selection statements:
```
if
if-else
nested-if
if-else-if
switch-case
jump – break, continue, return
```
These statements allow you to control the flow of your program’s execution based upon conditions known only during run time.

### if: if statement is the most simple decision making statement. It is used to decide whether a certain statement or block of statements will be executed or not i.e if a certain condition is true then a block of statement is executed otherwise not.
```
if(condition) 
{
   // Statements to execute if
   // condition is true
}
```
Example:
```
// Java program to illustrate If statement 
class IfDemo 
{ 
	public static void main(String args[]) 
	{ 
		int i = 10; 

		if (i > 15) 
			System.out.println("10 is less than 15"); 

		// This statement will be executed 
		// as if considers one statement by default 
		System.out.println("I am Not in if"); 
	} 
} 

```

