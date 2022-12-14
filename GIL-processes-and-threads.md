### GIL (Global Interpreter Lock)

- is a mutex(lock) that allows only one thread to hold control of the Python Interpreter 
- When a thread is running, it holds the GIL
- Python is not thread-safe and there is a globally enforced lock when accessing a Python object
- GIL forces threads to execute on only 1 core
   
* Multi-threading when the program is network bound = (threads are used in cases where the execution of a task involves some WAITING)
* Multi-processing when the program is CPU bound = (processes are used for parallel CPU computation)


- Python uses reference counting for memory management, it keeps track of the no of references that point to an object, when this reference reaches 0 the memory occupied by this object is released.  

```python
import sys
a = []
b = a
sys.getrefcount(a) # will return 3

## The count returned is generally one higher than you might expect because it includes the (temporary) reference as an argument to getrefcount().
```
- In order to protect the reference count variable from RACE CONDITION, locks have been added to all data structures that are shared across threads so that they are not modified inconsistently.


***
**Multiprocessing vs Multithreading**  

* Threading:
  * A new thread is spawned within the existing process 
  * Starting a thread is faster than starting a process (threads are light-weight processes)
  * Memory is shared between all threads of the same process
  * Mutexes are often necessary to control access to data
  * One GIL for all threads  

* Multiprocessing:  
  * A new process is started independently from the first process 
  * Starting a new process is slower than starting a thread  
  * Memory is not shared between processes  
  * Mutexes are not necessary (unless threading in the new process)
  * One GIL for each process


### Multithreading

* Create threads*:
* Without creating a class
* By extending the Thread class (standard method, we can override only run and __init__ methods)
* Without extending the Thread class


### Words to live by:

1) RACE CONDITION:  
A race condition is a situation in concurrent programming where two concurrent threads/processes compete for a resource and the resulting final state depends on who gets the resource first (e.g 2 threads increase or decrease the value of the reference count variable simultaneously)  

2) MUTEX:  
Provides mutual exclusion, only one process can be in the critical section at a time