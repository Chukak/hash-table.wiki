## Macros (Only C/C++)

You can be use macros to get value from `void *`. For example:
```c
int a = GET_INT(tb_get_value(table, "key"));
printf("%i", a);
```
#### Macros
* `GET_INT` - returns an integer value from the pointer (`int`).
* `GET_FLOAT` - returns a float value from the pointer(`float`).
* `GET_DOUBLE` - returns a double value from the pointer(`double`).
* `GET_CHAR` - returns a character from pointer(`char`).
* `GET_STRING` - returns string(`char *`).
* `GET_CUSTOM_TYPE` - returns a custom type from the pointer (Using this macro can lead to undefined behavior).
A macros example:
```c
int a = GET_INT(tb_get_value(table, "key"));
```
A custom type example:
```c
Type t;
tb_insert_item(table, "key", &t);
Type t = GET_CUSTOM_TYPE(tb_get_value(table, "key"));
```