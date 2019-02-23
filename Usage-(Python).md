## Usage in Python
### Table class
#### Members:
* `table.size` - table size
* `table.count` - number of elements in the table
* `table.empty` - the table is empty or not. Can be `True` or `False`.

#### Methods:
* `table.items()` - the iterator on elements.
* `table.get()` - function, returns a value by key.
* `table.insert()` - function, inserts a value by key. Returns position.
* `table.delete()` - function, removes a value by key. Returns `True` if the deletion is successful, otherwise `False`.
* `table.find()` - function, searches an item by key. Returns a tuple in the format `("key", value)` if the key is exists. If the key does is not exists, returns a tuple in the format `("", None)`.

### How to compile
This library can be compiled as a python module. For example, in Linux:
```bash
cd python
python setup.py built_ext --inplace
```
If you need a special path for the `Python.h` and `structmember.h` headers:
```bash
python setup.py build_ext --inplace --include-paths /usr/include/python3.6
```

In python:
```python
from hashtable import Table
```

### How to use
#### Create table
Create a table with a static size. Create the `Table` class. Pass the size as the first parameter.
```python
table = Table(size);
```

#### Insert items
Call the `insert` method from the `Table` class. Pass the name of the key as the first parameter, the value as the second.
Returns the position of the item.
```python
table.insert("key1", 45)
```

#### Change value
Call the `insert` method from the `Table` class with the name of the key, if you want to change the value by key.
Pass the name of the key as the first parameter, the value as the second. 
```python
table.insert("key2", 45)
print(table.get("key2")) # 45
table.insert("key2", 64)
print(table.get("key2")) #64
```
#### Get value by key
To get the value call the `get` method fron the `Table` class with table and key. Returns the value.
Pass the name of the key as the first parameter. Returns a value by key. If an item does not exists in the table, returns `None`;

```python
a = table.get("key2")
print(a) 
```

#### Delete items
To delete a value by key call the `delete` method from the `Table` class. Returns `True` if the deletion is successful otherwise `False`. Pass the name of the key as the first parameter.
```python
deletion = table.delete("key1");
if deletion: 
    ...
a = table.get("key1")
print(a) # None
```

### Find items
To find the item call the `find` method from the `Table` class. 
Pass the key as the first parameter.
Returns the item or `("", None)`, if item does not exists. 
```python
key, value = table.find("key");
```

### For loop
In the `for` loop use the `items()` method from the `Table` class. Returns an iterator with tuples. 
Tuple has a key and value.
```python
for key, value in table.items(): 
    ...
```

#### Delete table
To delete the table call `del`. This is an optional action.
```python
del table
```