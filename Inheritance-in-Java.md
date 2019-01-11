### Inheritance in Java

![](https://github.com/jordy33/java/blob/master/inheritance/01.png?raw=true)
![](https://github.com/jordy33/java/blob/master/inheritance/02.png?raw=true)
![](https://github.com/jordy33/java/blob/master/inheritance/03.png?raw=true)
![](https://github.com/jordy33/java/blob/master/inheritance/04.png?raw=true)
![](https://github.com/jordy33/java/blob/master/inheritance/05.png?raw=true)
![](https://github.com/jordy33/java/blob/master/inheritance/06.png?raw=true)
![](https://github.com/jordy33/java/blob/master/inheritance/07.png?raw=true)
![](https://github.com/jordy33/java/blob/master/inheritance/08.png?raw=true)
![](https://github.com/jordy33/java/blob/master/inheritance/09.png?raw=true)
![](https://github.com/jordy33/java/blob/master/inheritance/10.png?raw=true)
![](https://github.com/jordy33/java/blob/master/inheritance/11.png?raw=true)
![](https://github.com/jordy33/java/blob/master/inheritance/12.png?raw=true)
![](https://github.com/jordy33/java/blob/master/inheritance/13.png?raw=true)
![](https://github.com/jordy33/java/blob/master/inheritance/14.png?raw=true)
![](https://github.com/jordy33/java/blob/master/inheritance/15.png?raw=true)
![](https://github.com/jordy33/java/blob/master/inheritance/16.png?raw=true)
![](https://github.com/jordy33/java/blob/master/inheritance/17.png?raw=true)
![](https://github.com/jordy33/java/blob/master/inheritance/18.png?raw=true)
![](https://github.com/jordy33/java/blob/master/inheritance/19.png?raw=true)
![](https://github.com/jordy33/java/blob/master/inheritance/20.png?raw=true)
![](https://github.com/jordy33/java/blob/master/inheritance/21.png?raw=true)
![](https://github.com/jordy33/java/blob/master/inheritance/22.png?raw=true)
![](https://github.com/jordy33/java/blob/master/inheritance/23.png?raw=true)
![](https://github.com/jordy33/java/blob/master/inheritance/24.png?raw=true)
![](https://github.com/jordy33/java/blob/master/inheritance/25.png?raw=true)
![](https://github.com/jordy33/java/blob/master/inheritance/26.png?raw=true)
![](https://github.com/jordy33/java/blob/master/inheritance/27.png?raw=true)
![](https://github.com/jordy33/java/blob/master/inheritance/28.png?raw=true)
![](https://github.com/jordy33/java/blob/master/inheritance/29.png?raw=true)
![](https://github.com/jordy33/java/blob/master/inheritance/30.png?raw=true)
![](https://github.com/jordy33/java/blob/master/inheritance/31.png?raw=true)
![](https://github.com/jordy33/java/blob/master/inheritance/32.png?raw=true)

### Code Example
```
public class Vehicle {
}


public class FourWheeler extends Vehicle{

}
public class TwoWheeler extends Vehicle{

}
public class Car extends FourWheeler{

}
```
![](https://github.com/jordy33/java/blob/master/inheritance/33.png?raw=true)
![](https://github.com/jordy33/java/blob/master/inheritance/34.png?raw=true)
![](https://github.com/jordy33/java/blob/master/inheritance/35.png?raw=true)
![](https://github.com/jordy33/java/blob/master/inheritance/36.png?raw=true)
![](https://github.com/jordy33/java/blob/master/inheritance/37.png?raw=true)
![](https://github.com/jordy33/java/blob/master/inheritance/38.png?raw=true)

### Code Example
```
class Parent {
    public void p1() {
        System.out.println("Parent method");
    }
}

public class Child extends Parent {
    public void c1() {
        System.out.println("Child method");
    }
}

public static void main(String[] args) {
        Child cobj = new Child();
        cobj.c1(); //Calling method of Child class 
        cobj.p1(); //Calling method of Parent class
    }
}
```

![](https://github.com/jordy33/java/blob/master/inheritance/39.png?raw=true)
![](https://github.com/jordy33/java/blob/master/inheritance/40.png?raw=true)
![](https://github.com/jordy33/java/blob/master/inheritance/41.png?raw=true)
![](https://github.com/jordy33/java/blob/master/inheritance/42.png?raw=true)
![](https://github.com/jordy33/java/blob/master/inheritance/43.png?raw=true)
![](https://github.com/jordy33/java/blob/master/inheritance/44.png?raw=true)
![](https://github.com/jordy33/java/blob/master/inheritance/45.png?raw=true)
![](https://github.com/jordy33/java/blob/master/inheritance/46.png?raw=true)
![](https://github.com/jordy33/java/blob/master/inheritance/47.png?raw=true)
![](https://github.com/jordy33/java/blob/master/inheritance/48.png?raw=true)

### Code Example
```
class Parent {
    int id=11; 
    String name="Adil"; 
} 
public class Child extends Parent {
    public void display() {
        System.out.println("ID is: " + id);
        System.out.println("Name is: " + name);
    }
}
public static void main(String[] args) { 
    Child obj = new Child(); 
    obj.display(); 
} 
```

![](https://github.com/jordy33/java/blob/master/inheritance/49.png?raw=true)
![](https://github.com/jordy33/java/blob/master/inheritance/50.png?raw=true)
![](https://github.com/jordy33/java/blob/master/inheritance/51.png?raw=true)
![](https://github.com/jordy33/java/blob/master/inheritance/52.png?raw=true)
![](https://github.com/jordy33/java/blob/master/inheritance/53.png?raw=true)
![](https://github.com/jordy33/java/blob/master/inheritance/54.png?raw=true)
![](https://github.com/jordy33/java/blob/master/inheritance/55.png?raw=true)
![](https://github.com/jordy33/java/blob/master/inheritance/56.png?raw=true)
![](https://github.com/jordy33/java/blob/master/inheritance/57.png?raw=true)
![](https://github.com/jordy33/java/blob/master/inheritance/58.png?raw=true)
![](https://github.com/jordy33/java/blob/master/inheritance/59.png?raw=true)
![](https://github.com/jordy33/java/blob/master/inheritance/60.png?raw=true)
![](https://github.com/jordy33/java/blob/master/inheritance/61.png?raw=true)
![](https://github.com/jordy33/java/blob/master/inheritance/62.png?raw=true)
![](https://github.com/jordy33/java/blob/master/inheritance/63.png?raw=true)
![](https://github.com/jordy33/java/blob/master/inheritance/64.png?raw=true)
![](https://github.com/jordy33/java/blob/master/inheritance/65.png?raw=true)
![](https://github.com/jordy33/java/blob/master/inheritance/66.png?raw=true)
![](https://github.com/jordy33/java/blob/master/inheritance/67.png?raw=true)
![](https://github.com/jordy33/java/blob/master/inheritance/68.png?raw=true)
![](https://github.com/jordy33/java/blob/master/inheritance/69.png?raw=true)
![](https://github.com/jordy33/java/blob/master/inheritance/70.png?raw=true)
![](https://github.com/jordy33/java/blob/master/inheritance/71.png?raw=true)

### Code Example
```
class Faculty {
    float total_sal=0, salary=1000;
}
class HRA extends Faculty {
    float hra=2000;
}
class DA extends HRA {
    float da=3000;
}
class Science extends DA {
    float bonus = 4000;
    public static
}
void main(String args[]) {
    Science obj=new Science();
    obj.total_sal=obj.salary+obj.hra+obj.da+obj.bonus;
    System.out.println("Total Salary is:"+obj.total_sal);
}
```
![](https://github.com/jordy33/java/blob/master/inheritance/72.png?raw=true)
![](https://github.com/jordy33/java/blob/master/inheritance/73.png?raw=true)
![](https://github.com/jordy33/java/blob/master/inheritance/74.png?raw=true)
![](https://github.com/jordy33/java/blob/master/inheritance/75.png?raw=true)
![](https://github.com/jordy33/java/blob/master/inheritance/76.png?raw=true)
![](https://github.com/jordy33/java/blob/master/inheritance/77.png?raw=true)
![](https://github.com/jordy33/java/blob/master/inheritance/78.png?raw=true)
![](https://github.com/jordy33/java/blob/master/inheritance/79.png?raw=true)
![](https://github.com/jordy33/java/blob/master/inheritance/80.png?raw=true)
![](https://github.com/jordy33/java/blob/master/inheritance/81.png?raw=true)
![](https://github.com/jordy33/java/blob/master/inheritance/82.png?raw=true)
![](https://github.com/jordy33/java/blob/master/inheritance/83.png?raw=true)
![](https://github.com/jordy33/java/blob/master/inheritance/84.png?raw=true)
![](https://github.com/jordy33/java/blob/master/inheritance/85.png?raw=true)
![](https://github.com/jordy33/java/blob/master/inheritance/86.png?raw=true)
![](https://github.com/jordy33/java/blob/master/inheritance/87.png?raw=true)
![](https://github.com/jordy33/java/blob/master/inheritance/88.png?raw=true)
![](https://github.com/jordy33/java/blob/master/inheritance/89.png?raw=true)
![](https://github.com/jordy33/java/blob/master/inheritance/90.png?raw=true)
![](https://github.com/jordy33/java/blob/master/inheritance/91.png?raw=true)
![](https://github.com/jordy33/java/blob/master/inheritance/92.png?raw=true)
![](https://github.com/jordy33/java/blob/master/inheritance/93.png?raw=true)
![](https://github.com/jordy33/java/blob/master/inheritance/94.png?raw=true)
![](https://github.com/jordy33/java/blob/master/inheritance/95.png?raw=true)
![](https://github.com/jordy33/java/blob/master/inheritance/96.png?raw=true)
![](https://github.com/jordy33/java/blob/master/inheritance/97.png?raw=true)
![](https://github.com/jordy33/java/blob/master/inheritance/98.png?raw=true)
![](https://github.com/jordy33/java/blob/master/inheritance/99.png?raw=true)

