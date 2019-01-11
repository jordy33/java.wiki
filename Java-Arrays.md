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
### Arrays.toString() 
Description:
Returns a string representation of the contents of the specified array. The string representation consists of a list of the array’s elements, enclosed in square brackets (“[]”). Adjacent elements are separated by the characters “, ” (a comma followed by a space). Returns “null” if a is null.

In case of an Object Array, if the array contains other arrays as elements, they are converted to strings by the Object.toString() method inherited from Object, which describes their identities rather than their contents.

```
// Java program to demonstrate working of Arrays.toString() 
import java.io.*; 
import java.util.*; 

class GFG { 
	public static void main(String[] args) 
	{ 
		// Let us create different types of arrays and 
		// print their contents using Arrays.toString() 
		boolean[] boolArr = new boolean[] { true, true, false, true }; 
		byte[] byteArr = new byte[] { 10, 20, 30 }; 
		char[] charArr = new char[] { 'g', 'e', 'e', 'k', 's' }; 
		double[] dblArr = new double[] { 1, 2, 3, 4 }; 
		float[] floatArr = new float[] { 1, 2, 3, 4 }; 
		int[] intArr = new int[] { 1, 2, 3, 4 }; 
		long[] lomgArr = new long[] { 1, 2, 3, 4 }; 
		Object[] objArr = new Object[] { 1, 2, 3, 4 }; 
		short[] shortArr = new short[] { 1, 2, 3, 4 }; 

		System.out.println(Arrays.toString(boolArr)); 
		System.out.println(Arrays.toString(byteArr)); 
		System.out.println(Arrays.toString(charArr)); 
		System.out.println(Arrays.toString(dblArr)); 
		System.out.println(Arrays.toString(floatArr)); 
		System.out.println(Arrays.toString(intArr)); 
		System.out.println(Arrays.toString(lomgArr)); 
		System.out.println(Arrays.toString(objArr)); 
		System.out.println(Arrays.toString(shortArr)); 
	} 
} 

```