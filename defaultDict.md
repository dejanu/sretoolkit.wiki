* **defaultdict** tool is a container in the collections class of Python. It's similar to the usual dictionary (dict) container, but it has one difference: The value fields' data type is specified upon initialisation.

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