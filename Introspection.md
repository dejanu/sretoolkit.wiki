
[Built-in functions](https://docs.python.org/3/library/functions.html)
[Data model and protocols](https://docs.python.org/3.4/reference/datamodel.html)

# Functions

* **dir([object])** = without args returns the _list_ of names in the current local scope and with args returns a list of valid attributes for that object .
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

##  Get/Check the path from where a certain module is imported:  

```python
import sys  
sys.module['module_name']

sys.modules.get('os','module not imported')
```
or
```python
import os
print(os.__file__)
```
  

## Execute python command in shell and writing multiple instructions on one line:  
`$ python -c 'import os; print(os.getcwd())'`   

## Execute python script and remain in interpreter   
` python -i script.py `


