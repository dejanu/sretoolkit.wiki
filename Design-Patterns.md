1. **Creational** (Polymorfism, Singleton)

- create object in a systematic way (e.g different sub-types of objects (of the same class) can be created at runtime)


2. **Structural** (Inheritance)

- establish useful relationships between sw components in certain configurations  
- INHERITANCE = relation between parent and child classes. Child class can keep/add/override method from parent class

3. **Behavioural** (Related to methods and their signature)

- best practices for objects interaction (define protocols in between these objects)  
- POLYMORPHISM = relies on inheritance (enables the parent class to be manifested into any of its child classes). The true nature of the object it is hidden until RUNTIME
( e.g .speak() for an cat(animal) object)


***
## GOTcha

**Python closures are late binding** . 
- _Closure_ is a function object that remembers values in enclosing scope even if they are not present in memory
- AKA extend the scope of the inner function (e.g bellow extend the scope of _inner_f_
```
def outside_f(text):
    t = text
    def inner_f():
      print(t)

    #RETURN CLOSURE
    return inner_t

#CLOSURE allows to invoke inner_t OUTSIDEs her SCOPE
if __name__ == '__main__': 
    myFunction = outerFunction('Hey!') 
    myFunction()
```
- Late binding closure:
```
def create_multipliers():
    return [lambda x: x*i for i in range(5)]

for m in create_multipliers():
    print(m(2)) # it will print 8 8 8 8 8 
```
- Whenever the returned functions are called the value of `i` is looked up in the surrounding scope at call time
so a fix for this will be:
```
def create_multipliers():
    return [lambda x, i=i : i * x for i in range(5)]
```



