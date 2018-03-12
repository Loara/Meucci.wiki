To create template types or functions, their names must be followed by all template parameters used enclosed by square brackets. There are two types of template parameters

 * **type** parameters: it can be name of a generic type. Parameter name follows `typ` keyword. You can add some limitations about types it can represent: with *number* type can be only integer number (`long`, `ushort`, `int`, ...), with reference only reference types. With reference limitation you can force it to extend a reference type whose name follows `extends` keyword.

` * **number** parameters: it can be any integer unsigned constant. Its name follows `num` keyword and precedes a number expressing its type (0 is `ubyte`, 1 is `ushort`, 2  `uint`, 3  `ulong`).

Example:

```
type temp[typ T reference extends Fraction, num N 3]{
 init(){
 ...
 }
...
}
```

defines for temp two template: T a reference type parameter extending Fraction, N `ulong` number parameter.

```
temp[Intero, 3] var = :new temp[Intero, 3]();
//Allocates variable of type temp with T=Intero and N=3
```
