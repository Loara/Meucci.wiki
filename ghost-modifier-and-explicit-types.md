Sometimes you need to access to a particular field of a type only with functions in order to protect data  or create a *fake field* that doesn't exist but two function can simulate reading and writing operations. Using `ghost` memorization modifier to a field compiler won't assign memory to it, but if you try to access it you can generate an error during program executing.

To assign a read function  called `get` and/or a write function called `set` you should create a block immediately after field declaration and before `;`. These two functions should respect these rules:

 1. `get` function must have field type as return type and mustn't have any input parameter;

 1. `set` function must have `void` as "return type" and one input parameter of the same type of its field.

Both function types can use `this` variable.

Example:

```
type Fraction{
 int num;
 int den;
 ghost int oden{
  int get(){
   return den;
  }
  void set(int val){
   if(val == 0)
    this.den = 1;
   else
    this.den = val;
  }
 };
}
...
Fraction f;
int d, e;
...
d = f.den;
e = f.oden;
//these two lines are equivalent
f.oden = 3; //writes 3 in den
f.oden = 0; //writes 1 in den
```

If you want to improve access performance and don't need access with functions you won't declare any field of that type `ghost` (or `gpacked`). But other unused structures (like *vtables*) will be created reducing performances. Declaring the entire type `explicit` you avoid to create all useless structures that reduce access speed or increase memory usage

```
type explicit Struct{
...
```

In explicit types if you use other access modifiers compiler generates an error.
 
However explicit types can extend or be extended by only explicit types (see [inheritance](Inheritance) section for more informations) and they **can't have any destructor***.