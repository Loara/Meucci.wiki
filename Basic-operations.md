## Basic operations

Operations are defined with a name, which can be formed only by symbols:

    | $ % & + - * / \ ? ^ < > = | ~ @

or letters following `:` (Es. `:new`). All operations have only one (operation symbol precedes always operand) or two (symbol is between them) parameters. These are fundamental operations in Meucci, generated directly by compiler:

*Two parameters oerations*:

* `+ - * / :mod` Respectively addition, subtraction, multiplication, division and remainder between integer types
* `& | :xor` Bitwise and, or , exclusive or between integer types
* `== < > <= >= !=` Integer comparison
* `&& || ->` Logic operations between logic expressions (returning `boolean`), respectively logic and, or and implication
* `<< >>` Make a left or right shift respectively as bits as return value of second expression. First expression returns integer type, the second `ubyte`
* `+ - * /` These operations work even if both operands return `real`

*One parameter operations*:

* `++ -- - ~ :Ilog` Increases, decreases by one an integer value, two's complement (number opponent), one's complement and integer part of logarithm to base 2. Contrary to C/C++, first two operations don't modify expression, so this example
```
++3;
```
is correct
* `!` It's applicated to logic expressions, returns it negated
* `:sqrt` Applicated to `real` expressions, returns square root

Examples:

    declare{
     int a b;
     boolean x;
    }
    a = 4 - 8;
    b = a << u1b;
    X = (++ a > b) -> (12 != 12)

In spite of other programming languages, Meucci associativity rules are:

* One parameters operations have always priority over two parameters operations
* If two or more one parameter operations are applied to the same expression they'll executed from right to left
* Two parameters operations are always executed from left to right

This last rule usually makes life difficult for skiled (C and Fortran) programmers. For example this expression:

    3 + 4 * 6

returns 42 instead of 27 as expected. To resolve it you can use parenthesis

    3 + (4 * 6)

### First parameter elision
Suppose we have this code lines:

    declare{
     int a;
    }
    a = 4;
    a = a + 2;

At second line expression on the left side of `+` and that on the left side of `=` are equal, so it's possible to remove it obtaining:

    a =+ 2;

We note that between operation symbol and `=` symbol there isn't any space, or it'll be interpreted as a one parameter operation. It isn't possible to elide parameter of one parameter operation.