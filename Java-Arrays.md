### Java Arrays

Arrays class in Java
The Arrays class in java.util package is a part of the Java Collection Framework. This class provides static methods to dynamically create and access Java arrays. It consists of only static methods and the methods of Object class. The methods of this class can be used by the class name itself.

### Class Hierarchy:
```
java.lang.Object
 ↳ java.util.Arrays
```
### Class Declaration:
```
public class Arrays
    extends Object
```
### Syntax to use Array:
```
Arrays.<function name>;
```
Example
```
// Java program to demonstrate 
// Array.asList() method 

import java.util.Arrays; 

public class Main { 
	public static void main(String[] args) 
	{ 

		// Get the Array 
		int intArr[] = { 10, 20, 15, 22, 35 }; 

		// To convert the elements as List 
		System.out.println("Integer Array as List: "
						+ Arrays.asList(intArr)); 
	} 
} 


```
### This method finds and returns the index of the first unmatched element between the two specified arrays.
```
// Java program to demonstrate 
// Array.mismatch() method 

import java.util.Arrays; 

public class Main { 
	public static void main(String[] args) 
	{ 

		// Get the Arrays 
		int intArr[] = { 10, 20, 15, 22, 35 }; 

		// Get the second Arrays 
		int intArr1[] = { 10, 15, 22 }; 

		// To compare both arrays 
		System.out.println("The element mismatched at index: "
						+ Arrays.mismatch(intArr, intArr1)); 
	} 
} 

```
### This method sorts the specified array using parallel sort.
```
// Java program to demonstrate 
// Array.parallelSort() method 

import java.util.Arrays; 

public class Main { 
	public static void main(String[] args) 
	{ 

		// Get the Array 
		int intArr[] = { 10, 20, 15, 22, 35 }; 

		// To sort the array using parallelSort 
		Arrays.parallelSort(intArr); 

		System.out.println("Integer Array: "
						+ Arrays.toString(intArr)); 
	} 
} 
```
### This method sorts the complete array in ascending order.
```
// Java program to demonstrate 
// Array.sort() method 

import java.util.Arrays; 

public class Main { 
	public static void main(String[] args) 
	{ 

		// Get the Array 
		int intArr[] = { 10, 20, 15, 22, 35 }; 

		// To sort the array using normal sort- 
		Arrays.sort(intArr); 

		System.out.println("Integer Array: "
						+ Arrays.toString(intArr)); 
	} 
} 

```