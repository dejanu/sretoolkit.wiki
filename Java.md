### JDK vs JRE vs JVM

To build and run Java applications, a Java Compiler, Java Runtime Libraries, and a Virtual Machine are required
* Java Development Kit (tool necessary to compile and package Java programs) - includes  JRE 
* Java Runtime Environment (runtime in which java bytecode is executed)   
* Java Virtual Machine (an abstract machine that provides the run-time environment, and searches the **main** entry-point)   


* In java **call by value** is always used.
call by value =  a copy of actual arguments is passed to formal arguments of the called function
call by reference = the location (address) of actual arguments is passed to formal arguments of the called function  


```java
public class Example {
    int data = 50;

    void change(int data) {
        data = data + 100;// changes will be in the local variable 
        System.out.println("after add " + data);
        }

    public static void main(String args[]) {
        Example op = new Example();
        System.out.println("before change " + op.data); //50
        op.change(500); //500
        System.out.println("after change " + op.data); //50
    }
}
```
## Access modifiers

|modifier| class         | Package       | Subclass  |
---------| ------------- |:-------------:| ---------:|
 PUBLIC  | +             | +             |+          |
PROTECTED| +             | +             |+          | 
  PRIVATE| +             |               |           |    

`+` = accessible  
  package (packages are named groups of related classes) 

## Getters and Setters   

- methods for retrieving and updating the value of a variable   

```java
public class SimpleGetterAndSetter {
    private int number;
 
    public int getNumber() {
        return this.number;
    }
 
    public void setNumber(int num) {
        this.number = num;
    }
}

SimpleGetterAndSetter obj = new SimpleGetterAndSetter();

obj.number = 10; //compile error since number is private

obj.setNumber(10);  //setter
int num = obj.getNumber(); //getter

```
### Abstract class
- if a class contains an abstract method then the class itself must be declared abstract

```java
public abstract class GraphicObject {
        //declare fields and non abstract methods

        //abstract methods are declared without any implementation
       
        abstract void draw(double deltaX, double deltaY); 
```

- the subclass which inherits the abstract class must provide implementations for all the abstract methods from the parent class, if not then the subclass must also be declared abstract

### Interface 
- class-like, which only contains the **methods signature** without any implementation


```java
public interface MyBicycle {
     public String hello ="brand";

     public void sayHello();
     void changeGear ( int newValue);
     void speedUp (int increment);
     void brake (int decrement);
}

class Bike **implements** MyBicycle {
     int gear = 0;
     int speed = 0;
     
      // The compiler requires that all methods from Interface should be implemented

      void changeGear( int newValue) {
         gear = newValue;     
    }

      void speedUp (int increment) {
          speed = speed + increment
    }

}
```
### Interface
1. Inside interface every method is always public or abstract (100% pure abstract class)
2.  We can not declare interface methods with the following access modifiers: 
   * private
   * protected 
   * final
   * static
3. Every variable in interface is: public, static and final (whether we declare it or not) => private, protected, transient and volatile modifiers can not be applied to variable  
4. We can not create object from interface so serialization is not applicable 
5. Variable must be initialized at declaration time, otherwise we will have compile time error

### Abstract classes
1. Can have abstract and concrete methods
2. Every variable   

## Singleton
-  a class that can have only one instance at a time
-  to make a class singleton we must make the constructor private 


## Overriding vs Overloading

- Overloading = two methods have the same name but different signatures
- Overriding = allows a child class to override the method from parent class 


![Overriding vs OverLoad](https://www.programcreek.com/wp-content/uploads/2009/02/overloading-vs-overriding.png)   

In Java all non-static methods are by default **virtual**. The virtual behavior is used in C# to redefine virtual method in derived classes


***

### Links:

* https://whichjdk.com/