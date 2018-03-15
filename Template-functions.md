There are also functions of template, or rather functions defined by compiler accepting template parameters and returning a new template parameter:

 * `SIZEOF` Accepts a type template and returns dimension of memory allocated for a variable;

 * `DIMENSION` Accepts a reference type template and returns dimension of that object (space allocated with `:new`, `:stack`, ...);

 * `SUM` Adds two or more number parameters;

 * `PROD` Multiply two or more number parameters;

When you use a function of template, it's to be preceded by `#` symbol and its parameters must be enclosed by parenthesis, also `SUM` and `PROD` functions follow a number declaring its return type (`0` for `ubyte`, `1` for `ushort`, `2` for `uint`, `3` for `ulong`):

```
uint vay = #SUM2(u2, 3);
```
