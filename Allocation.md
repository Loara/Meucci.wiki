Every time you declare a reference variable, actually you create a variable containing a pointer that should point to object but, because we haven't already created a valid object, it points to random unclear memory location.

To avoid it overwrites critical informations (in exceptional cases the entire system could crash) you should initialize pointer to points your object. If you don't want to create an object you should use `null` constant (you can use it also with \code{pt} variables:

```
Fraction var = null;
pt pointer = null;
```

But if you want to create a valid object Meucci provides some pseudo-operations you can use in order to create and use objects:

 * `:stack` allocates object in your stack. This allocation method is very fast, but the object will be automatically destroy when program leaves block where it's been created;

 * `:new` allocates object in heap. This allocation method is slower than `:stack` but object won't be destroyed automatically, so this objects can be returned by functions/operations. When you want to destroy it you have to use `:destroy` pseudo-istruction;

 * `:static` statically allocates object. It's as fast as :stack, but like `:new` it won't be destroyed when out of creation block. Object is created *once*, even if you put it into a cycle or a function called more times. You *mustn't* try to destroy it, or program could crash at any time. It's often used in modules initializers.

In order to allocate object you should follow one of these pseudo instructions to a **constructor calling** (see [Constructors](Constructors) page for more information about constructors) instead of type name like C++ or Java.