### Custom ArrayList in Java

Prerequisite – ArrayList in Java
ArrayList in Java (equivalent to vector in C++) having dynamic size. It can be shrinked or expanded based on size. ArrayList is a part of collection framework and is present in java.util package.
An ArrayList:
```
ArrayList <E> list = new ArrayList <> ();
```
E here represents an object datatype e.g. Integer. The Integer class wraps a value of the primitive type int in an object. An object of type Integer contains a single field whose type is int.
![](https://github.com/jordy33/java/blob/master/arraylist/01.png?raw=true)

Custom ArrayList: A custom arraylist has attributes based on user requirements and can have more than one type of data. This data is provided by a custom inner class which is formed by combination of various primitive object datatypes.

Consider a case when we have to take input as N number of students and details are:
roll number, name, marks, phone number
A normal method using object arraylist would be:
```
  // define 4 ArrayLists and save data accordingly in
   // each of them.
    
   // roll number arraylist
   ArrayList<Integer> roll = new ArrayList<>(); 

   // name arraylist
   ArrayList<String> name = new ArrayList<>();

   // marks arraylist
   ArrayList<Integer> marks = new ArrayList<>();

   // phone number arraylist
   ArrayList<Long> phone = new ArrayList<>();

   // and for n students
   for(int i = 0; i < n; i++)
   {
     // add all the values to each arraylist 
     // each arraylist has primitive datatypes
     roll.add(rollnum_i);
     name.add(name_i);
     marks.add(marks_i);
     phone.add(phone_i);
  }
```
![](https://github.com/jordy33/java/blob/master/arraylist/02.png?raw=true)
