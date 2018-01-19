## Functions overloading
Like C++, Meucci permits functions (and operations) overloading. This is possible because Meucci compiler distinguishes functions not only by them names, but also by input parameters types. Every time it's used an overloaded function compiler decides which function use analyzing expressions passed as parameters return values.

Return type is *not* used for discerning functions, so this example

    ...
    int funz(ubyte a)
    ...
    uint funz(ubyte v)
    ...

will generated an error when it'll be compiled.

## Recursion
You can use recursion (technique that allows function to call itself) in Meucci program, simply adding a normal function call inside same function body. 

This algorithm calculates the great common divisor of two unsigned integers using recursion:

    uint gcd(uint a, uint b){
     if(b == u0)
      return a;
     else
      return gcd(b, a :mod b);
    }
