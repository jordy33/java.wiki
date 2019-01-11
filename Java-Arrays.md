### Java Arrays
```
// Java program to demonstrate 
// Array.fill() method 

import java.util.Arrays; 

public class Main { 
	public static void main(String[] args) 
	{ 

		// Get the Arrays 
		int intArr[] = { 10, 20, 15, 22, 35 }; 

		int intKey = 22; 

		Arrays.fill(intArr, intKey); 

		// To fill the arrays 
		System.out.println("Integer Array on filling: "
						+ Arrays.toString(intArr)); 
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