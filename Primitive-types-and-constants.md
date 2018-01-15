## Primitive types

In Meucci there are two types class differentiated by how datas are stored in memory: **primitive** types are the simplest because address associated to variable points directly to data; **reference** types instead contain a pointer to data. 

Primitive types are determined directly by compiler, and are:

* `byte` integer signed number stored in 1 byte (between -128 and 127 included)
* `short` integer signed number stored in 2 bytes (between -32,768 and 32,767)
* `int` integer signed number stored in 4 bytes (between -2,147,483,648 and 2,147,483,647)
* `long` integer signed number stored in 8 bytes (between -9,223,372,036,854,775,808 and 9,223,372,036,854,775,807), available only on 64-bit platforms
* `ubyte` integer unsigned number stored in 1 byte (between 0 and 255)
* `ushort` integer unsigned number stored in 2 bytes (between 0 and 65,535)
* `uint` integer unsigned number stored in 4 bytes (between 0 and 4,294,967,295)
* `ulong` integer unsigned number stored in 8 bytes (between 0 and 18,446,744,073,709,551,615), available only on 64-bit platforms
* `char` character in 1 byte (ASCII)
* `real` double precision floating point number (52 bit mantissa, 11 bit exponent)
* `pt` generic pointer (like `void *` of C), dimension depends by architecture
* `boolean` boolean value (true or false) stored in 1 byte

## Constants

Costants are values determined at compilation time, `2, 4, 8` are constants examples. As variables, constants have a type, whis is determined by these rules:

* An `u` o `U` before integer numeric constant says type is unsigned, otherwise it's signed;
* If numeric constant ended with `b` or `B` then it's `byte` or `ubyte`, if `s` or `S` then `short` or `ushort`, if `l` or `L` then `long` or `ulong`, otherwise `int` or `uint`
* ASCII characters must be enclosed by two `'`
* Floating point constants must contain only a dot, followed by at least one digit (also 0) 
Examples of constants:

    43
    u12S
    76b
    45.0
    U11
    908753129L
    'h'
    123.45632

whose types are respectly: `int, ushort, byte, real, uint, long, char, real`. The one `pt` constant is `null`, which is always an illegal address (there are other methods to assign to `pt` variables a valid address).
