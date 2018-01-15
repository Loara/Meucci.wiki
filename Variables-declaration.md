## Instructions block and variable declaration

An **Instructions block** is simply a finite sequence of instructions enclosed by two curly brackets `{` and `}`. At the beginning of block you can declare one or more variables that can be used only inside it.

If you want to declare some variables you have to use `declare` keyword before any instruction inside that block in the following manner:

    {
     declare{
      int a b c;
      ulong av7 rt2;
     }
     ...
     ...
    }

In this example we've declared three `int` variables `a, b, c` and two `ulong` variables `av7, rt2`. Variables names must start with a letter but can contain also numbers.

When a variable is declared in value is generally unknown, so it should be inizialized with `=` symbol:

    a = ...

where in place of three dots must be an expresion returning an object of the same type (or extending it if it's a reference type) of `a`.

Assignation of a value to a variable is an instruction, so it must be ended with `;`

    a = 32;
    b = -3;
    av7 = u675L;
    c = a + b -3;
