"Everything in Python is an object, and almost everything has attributes and methods. All functions have a built−in
attribute `__doc__` , which returns the doc string defined in the function's source code. The sys module is an
object which has (among other things) an attribute called path. Everything is an object in the sense that it can be
_assigned to a variable or passed as an argument to a function_"    

  
Java support function _overloading_ (one class can have multiple methods with the same name but a different number of arguments or arguments of different types). 
Python supports neither of these, it has no form of function overloading whatsoever.  Methods are defined solely by their name, and there can be only one method per class with a given name. 
So if a descendant class has an `__init__` method, it always overrides the ancestor `__init__` method, even if the descendant defines it with a different argument list. And the same rule applies to any other method.  
  
**"Derived classes may override methods
of their base classes. Because methods have no special privileges when calling other methods of the same object, a
method of a base class that calls another method defined in the same base class, may in fact end up calling a method
of a derived class that overrides it. (For C++ programmers: all methods in Python are effectively virtual.)"**  

Like most languages, Python has the concept of private elements  
· Private functions, which can't be called from outside their module  
· Private class methods, which can't be called from outside their class  
· Private attributes, which can't be accessed from outside their class

```python
class counter(object):    
   ##class atribute == static variable    
   count = 0    
   ##private attribute    
   __private_attribute = "private"   
    
print(counter()._counter__private_attribute)
```
##  Functions first-class objects    

  * Object collection of data ( a type, unique id, data-content, methods)
`def f(x): return x*2`
```python
f #<function __main__.f(x)>
f.__class__ #<class 'function'>

type(f) # class function 

id(f) #123834435
f # hex(id(f))
f.__name__ #f

#when the function is called, under the hood the __call_ method is evaluated/called
f.__call__(3) #6

#get the list with all attributes dir(f)
f.__dir__()
```
  * function can be passed around and used as arguments  

```python
def increment(a):
    return a+1

def double(a):
    return a*2

#first double then increment
increment(double(5)) #return 11

# define INNER function
def double(func_obj,arg):
	return func_obj(arg)*2

double(increment,5) #returns 12
```

# Staticmethod vs Classmethod:  

A method is a function that is stored as a class attribute, more exactly is a function object created by `def` statement.  

`@staticmethod` is a way of putting a function into a class (because it logically belongs there and is not bound to an instance), while indicating that it does not require access to the class

`@classmethod` decorator can be called with an instance of a class or directly by the class itself as its first argument.


```python
class MyClass:

	@staticmethod
	def the_static_method(x):
		return x+1
	@classmethod
	def the_class_method(cls, name):
		if isinstance(name,str):
			return name.upper()

# will return 6
MyClass.the_static_method(5)

# will return "TEST"
MyClass.the_class_method("test")
```

# Inheritance:  

**Other programming languages are "extending" constructors and other events, where the ancestor's method is called automatically before the descendant's method is executed.**
**Python does not do this; you must always explicitly call the appropriate method in the ancestor class.**  
Old style classes use **DLR** or depth-first left to right algorithm whereas new style classes use **C3 Linearization** algorithm
```python

class A():pass

class B():pass

class C(A,B):pass

class D(B,A):pass

class E(C,D):pass

Traceback (most recent call last):
  File "<pyshell#86>", line 1, in <module>
    class E(C,D):pass
TypeError: Cannot create a consistent method resolution
order (MRO) for bases A, B 

it is not possible to derive Class E from C, D as A precedes B in C, but in D, B precedes
```
```python
class A:
    def ceva():
        print("from A")


class B:
    def ceva():
        print ("from B")


class C(A,B): pass
##    def ceva():
##        print ("from C")


class D(A,B):
    def ceva():
        print("from D")

class E(C,D):
    pass

if __name__ == "__main__":
    # prints "from D"
    E.ceva
```
**Calling the constructor from parent class using super()**  
```python
class A(object):  
  def __init__(self):
     print('A')   

class B(object):  
  def __init__(self):
      print('B')   

class C(A,B):    
     #calling with super()  
     super().__init__()   
  def __init__(self):`   
      print('C')    
```
Super will call the constructor from the parent class according to MRO.   

Python supports it has no form of function overloading whatsoever. Methods are defined solely by their name, and
there can be only one method per class with a given name. So if a descendant class has an __init__ method, it
always overrides the ancestor __init__ method, even if the descendant defines it with a different argument list.
And the same rule applies to any other method. ("all methods in Python are effectively virtual" - Guido)      


***  
**super(clasa_locala,self).metoda_importata()**

```python
class BaseClass(object):        
     def __init__(self,name="Base Class ID"):        
                self.name = name          
                self.hard_code = "HardCoded atr"          

class ChildClass(BaseClass):    `      
         def __init__(self,surname="Child Class ID"):           
               self.surname = surname            
               ##the name attr from parent class is not available     `         
                super(ChildClass,self).__init__()
```
        


***  
Every object has [datamodel](https://docs.python.org/3/reference/datamodel.html) :  
- Identity (memory address) `is` operator compares the identity, and `id()` function returns the address 
- Type, determined by `type()` function 
- Value (mutable=value can change, immutable= value can't change) 

## Protocols

### Python Scope LEGB and closures:

* Local: within a function  
* Enclosing Function locals: within the local scope of all enclosing functions (e.g nested function)    
* Global: top level of a module file, or declared in a global in a def  
* Built-in: e.g `open`, `range`, `len`. You can view the global namespace using `globals()` function

```python
class Outer:
	x=6
	class Inner:
		x=5
	def f(self):
		x=7
		return self.Inner()

# what is the output of? => it will be 7 
Outer().f().x
```
### Closure 

**Closure** is a function object (stateful functions in Java)  that remembers values in enclosing scope even if they are not present in memory, AKA extending the scope of the inner function (e.g bellow extend the scope of _inner_ function. 
 
```
def outer():
	x=2
	def inner():
		return x
        # RETURN CLOSURE
	return inner

   
if __name__ == '__main__':
 
     outer  #<function outer at 0x0315C858>
     outer() #<function outer.<locals>.inner at 0x0224CC00>
     
     #CLOSURE allows to invoke inner OUTSIDEs her SCOPE
     outer()()
     #same as
     a=outer()
     a() #2
     
    print(f"{type(outer)}, {type(outer())}, {type(outer()())}")
    #<class 'function'>, <class 'function'>, <class 'int'>
```
 
### Iterator

* **Iterable** (string,list) - iterate over as much as you wish.
* **Iterator** - iterate over just once (implements `__iter__` and `__next__` methods).
* **Generator** - returns an iterator object.
* **yield** - returns a generator object . 

ITERABLE is an object upon which we can iterate over multiple times, in order to be/return an ITERATOR (object upon we can iterate over just once), the iterable object must implement `__iter__` method which return an iterator.  

```python
#FOR LOOP implementation
class SomeIterator: pass
      # implement __init__ __iter__ and __next__

x = iter(SomeIterator)
while True:
	try:
		x=next(x)
	except StopIteration
```
For loop statement will call the `__iter__` method upon the object which iterates on .  
```
The iterator protocol in Python 2.x consists of two methods: __iter__() 
called on an iterable object to yield an iterator, and next() called on an iterator object   
to yield the next item in the sequence. Using a for loop to iterate over an i . 
terable object implicitly calls both of these methods
```
1. Implements `__next__()` and `__iter__()` methods, where `__next__()` methods purpose is to fetch new values from the iterator and knowing about the current state of the of the iterable
2. Iterators are objects that allow you to traverse/process through all the elements of a CONTAINER, regardless of its specific implementation




### Generator (resumable function)
 
[generator_jeffknupp](https://jeffknupp.com/blog/2013/04/07/improve-your-python-yield-and-generators-explained/?fbclid=IwAR3m3SZ0L0I143QlLDD3M1PdjZGHlE6_Bzv56pAbr-7MJom4MgJEqIsepJA)  

1. Function (**SUBROUTINE**) sequence of program instructions that performs a specific task (returns a single value).  
  * return = return a single value and gives/returns control to its caller
  * yield = yields a series of values, and the transfer of control it's _temporary _and _voluntary _ which means that the function will regain the control.

2. Generator (**COROUTINES**) is a function that yields an iterator (which keeps track of state between calls)
  *  A generator is called like a function and the returned value is an **iterator** object.

```python
#generator expression <class 'generator'>
gen_ex = (x*2 for x in range(10))


def city_generator():
    """ function wich returns a GENERATOR """
    yield("Konstanz")
    yield("Zurich")
    yield("Schaffhausen")
    yield("Stuttgart")

c = city_generator()

print (c.__next__()) #Konstanz
print (next(c)) #Zurich
print (next(c)) #Schaffhausen
print (next(c)) #Stuttgart
print (next(c))
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
StopIteration
```
  * **Return** sends a specified value back to its caller whereas **Yield** can produce a sequence of values. We should use yield when we want to iterate over a sequence, but don’t want to store the entire sequence in memory.







