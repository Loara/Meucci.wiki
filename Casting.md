## Casting of types

Meucci programming language has a strong protection type mechanism: to every variable of a particular type it's possible to assign only constants or variables of the same type: if `a` is an `int` variable and `b` `long` then following istructions will generate compilation errors:

    a = u4;

    a = 4;
    b = a;

    a = 4 + 12b;

because `+` operation, as the others, requests both operands have same type.

Sometimes it would change temporarily an expression type. In this case you can use type **casting**: simply type of expression you want to convert is followed by new type name enclosed in parenthesis:

    a = 4;
    b = (long) a;
