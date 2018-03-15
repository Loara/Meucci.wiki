There are also functions of template, or rather functions defined by compiler accepting template parameters and returning a new template parameter:

 * `SIZEOF` Accepts a type template and returns dimension of memory allocated for a variable;

 * `DIMENSION` Accepts a reference type template and returns dimension of that object (space allocated with `:new`, `:stack`, ...);

 * `SUM` Adds two or more number parameters;

 * `PROD` Multiply two or more number parameters;

When you use a function of template, it's to be preceded by `#` symbol and its parameters must be enclosed by parenthesis

```
uint vay = #SUM(u2, 3);
```
