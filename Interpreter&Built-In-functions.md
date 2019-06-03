
[Built-in functions](https://docs.python.org/3/library/functions.html)
[Data model and protocols](https://docs.python.org/3.4/reference/datamodel.html)

# Functions
* **dir([object])** = without args returns the _list_ of names in the current local scope and with args returns a list of valid attributes fir that object  
 e.g.:  
`import struct`  
`dir()   # show the names in the module namespace   
['__builtins__', '__doc__', '__name__', 'struct']`  
`dir(struct)   # show the names in the struct module   
['Struct', '__builtins__', '__doc__', '__file__', '__name__',   
 '__package__', '_clearcache', 'calcsize', 'error', 'pack', 'pack_into',   
'unpack', 'unpack_from']`   

***

* **globals()**  = return a _dictionary_ with the current global symbol table of the current module   
e.g:  
>>> globals()  
{'__name__': '__main__', '__doc__': None, '__package__': None, '__loader__': <class '_frozen_importlib.BuiltinImporter'>, 
 '__spec__': None, '__annotations__': {}, '__builtins__': <module 'builtins' (built-in)>}
  

***

# Attributes:  
* **__ dict __** = returns a _dictionary_ with all the objects writable attributes  

##  Get the path from where a certain module is imported:  
`import sys`  
`sys.module['module_name']`  

## Execute python command in shell and writing multiple instructions on one line:  
`$ python -c 'import os; print(os.getcwd())'`   

## Execute python script and remain in interpreter   
` python -i script.py `

## Verify if class has attribute or method:

use `getattr()` to get the attribute, and `callable()` to verify it is a method:

```python
# verify if class Base has attribute foo
assert hasattr(Base, 'foo'), "there is no foo method in Base class
```

**list.sort** mutates the list in-place & returns None   
**sorted** creates a new list from the old & returns the new one, sorted.
