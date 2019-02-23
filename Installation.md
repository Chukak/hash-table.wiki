# C/C++
Clone this repository and install `.so` library
```bash
git clone https://github.com/Chukak/hash-table.git
cmake ..
```
Remember to copy `hashtable.h` for use in your projects.

# Python 2/3
This library can be compiled as a python module. But you must have `Python.h` and `structmember.h` on your system. In linux (Ubuntu) you can install using this command `apt-get install python-dev python3-dev`.
After it, go to the `python` directory and run command:
```bash
python setup.py built_ext --inplace
```
If you need a special path for `Python.h` and `structmember.h`:
```bash
python setup.py build_ext --inplace --include-paths /usr/include/python3.5
```

After installation, you can import hashtable:
```python
from hashtable import Table
```