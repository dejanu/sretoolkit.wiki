* Convert **str** which holds a json structure e.g: ```s = {\n  "_class" : "hudson.model.FreeStyleProject",\n  "actions" :[1,2,3]\n}``` to a **dict** which is a pretty json use :`json.loads(s)`   

json as str --> json.loads(str) --> json as dict



***
### [Build-in functions](https://docs.python.org/3/library/functions.html)


1.  `filter(function, iterable)`
  * applies the function received as first argument over an iterable and returns an iterator
  * it creates an iterator with values for whom **function returned  true** . 
Example:  

```
# filter (to keep) even numbers [0, 2, 4, 6, 8]
list(filter(lambda i:i%2 == 0,range(10)))

# it's a trap [1, 3, 5, 7, 9] , because i:i%2 returns 1 for odd number and filter evaluates 1 as True
list(filter(lambda i:i%2 ,range(10)))
```

2. `map(function, iterable, ...)`
  * returns an iterator that applies function to every item of iterable, yielding the results

3. `sorted(iterable, *, key = None, reverse = False)`
 * `list.sort()` mutates the list in-place & returns None (ONLY FOR LISTS)
 * `sorted(list)` sorts the **iterable list,tuple,set,str** and return a sorted LIST (FOR ITERABLE AND RETURNS LIST)
 * sort in reverse order `sorted(["b","y","c"], reverse = True)` returns `['y', 'c', 'b']`
 * even though you sorted a set the returned value will be a list  
`sorted('I like to sort')` will return [' ', ' ', ' ', 'I', 'e', 'i', 'k', 'l', 'o', 'o', 'r', 's', 't', 't']`
 * custom sort, just use **key** keyword argument and pass a function  
`sorted(["one","three","zero","tw"], key = len)` will return ['tw', 'one', 'zero', 'three']    
 * In Python2 we had **cmp** `sorted(iterable, cmp=None, key=None, reverse=False)` for custom **compare** functions (That function should take two arguments to be compared and then return a negative value for less-than, return zero if they are equal, or return a positive value for greater-than)   instead of **key **functions , implement your own sorting based on key functions:
```
 Sort a list of integers based on 
# their remainder on dividing from 7 
  
def func(x): 
    return x % 7
  
sorted([15, 3, 11, 7], key = func)
[7, 15, 3, 11] # remainders are [1,3,5,0] then sort based on reminders  
```  

4. `callable(object)`  
  * verify if object has `__call__()` attribute 
  * we can verify if object is a function or method aka verify if class has attribute or method:

5. `getattr(object, name)`  
  * `getattr(x,'foobar') == x.foobar` 
  * when you want to get the attribute, and `callable()` to verify it is a method:

6. `hasattr(object, name)`
  * verify if class Base has attribute foo `assert hasattr(Base, 'foo'), "there is no foo method in Base class")`

### Fun things

* For loop takes longer OUTSIDE of function

```python

for i in range (1000):
    print(i)
```

```python

def run_loop():
    for i in range(1000):
        print(i)
```
dis it and see that run_loop function uses LOAD_FAST instruction

* for ... else

   - the construct for--else was devised by Donald Knuth as a replacement for certain GOTO use cases 
   - "it is executed when the loop terminates through exhaustion of the list (with for) or when the condition becomes false (with while), but not when the loop is terminated by a break statement."


