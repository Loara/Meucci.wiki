Suppose we want to create a type with 127 distinct real types, we've three options. The first is to write manually all 127 real fields changing their names, the second is to create an array with 127 elements, but it'll generate high overhead and many memory problems because Meucci hasn't garbage collector (contary to Java). Meucci provides the third option, that is to use `packed` keyword followed by numbers of fields you want to create:

```
type tti{
 real et packed 127;
}
```

You can access to each field with an `uint` parameter

```
var.et[u59] = 34.89;
```

packed parameters can't have any memorization modifier or access function, also it's guaranteed all data of a packed field are placed in contiguous memory spaces.