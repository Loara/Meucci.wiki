Example code in [previous](Allocation) will generate an error when it's compiled, because `:new`, `:stack` and `:static` only allocate space in memory but don't initialize objects fields, leave them in unclear state. There are particular functions defined in a certain module that can be different from relative type module, and are called **constructors**. Every object must have at least one constructor (also if it's empty) or it won't be able to be created via `:new` or the others. Inside a constructor you can access object fields with a special variable called `this` of same type of the object you want to initialize.

Constructors can be declared like a normal function with only these limitation:

 1. You must use `constructor` keyword before declaration;

 1. Instead of return type you should put type name constructor will initialize.

A **destructor** is another function defined instead inside object and it's called when you destroy the object. Contrary to constructors you can define one and only one destructor in an object and it can't have any parameter. You can use `this` also in destructors.

Destructors must have `end` as name, you mustn't write return type and you end it with ; symbol. Both constructors and destructors can't return anything, so you can use only `return` *without* argument.

```
type Fraction{
 int num;
 int den;
 end(){
 
 };
}
constructor Fraction cons(int num, int de){
 this.num = num;
 this.den = de;
}
constructor Fraction init(int n){
 this.num = n;
 this.den = 1;
}
...
...
Fraction f = :new cons(1, 2);
Fraction g = :stack init(3);
```

NOTE: When an object allocated with `:stack` is destroyed (for example when program exits from a block), destruction will be called automatically.
