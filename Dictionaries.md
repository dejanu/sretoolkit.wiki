### Data-type

* Associative array (HASH MAPS) basically is a set of key: value pairs - by default unordered data-type
* Dictionary has O(1) search time complexity whereas list has O(n) time complexity
* KEYS must be UNIQUE and IMMUTABLE; Values can be anything: int, string, list, dict


### defaultDict
* **defaultdict** tool is a container in the collections class of Python. It's similar to the usual dictionary (dict) container, but it has one difference: The value fields' data type is specified upon initialization.
* also it will not throw `KeyError` if the key is not present and we try `dict.get('key')`

```python
from collections import defaultdict

d = defaultdict(list)

d['python'].append("awesome")

d['something-else'].append("not relevant")

d['python'].append("language")

for i in d.items():
    print i
``` 

Returns:

```python
('python', ['awesome', 'language'])
('something-else', ['not relevant'])
```