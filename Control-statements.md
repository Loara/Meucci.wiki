## Control statements

### if and if-else statements
These istructions are executed sequentially, but we usually need that some of these are executed only if certain condition has been satisfied. Like all other programming languages, Meucci provides `if` statement that execute a logic expression and execute next istruction (or block of istructions) if and only if expression returns `true`.

An example of `if` usage:

    declare{
     int x;
    }
    ...
    if(x > 0){
     x =- 1;
    }

Istruction `x =- 1` will be executed if and only if logic expression `x > 0` is satisfied.

There's also `if-else` statements:

    if(x > 0){
     x =- 1;
    }
    else{
     x =+ 1;
    }

In this case if `x > 0` then it executes `x =- 1`, else it executes `x =+ 1`.

### while and for statements
`while` statements executes several times an istruction (or istructions block) until secified logic expression returns `false`.

    declare{
     int x;
    }
    ...
    while(x > 0){
     x =- 1;
    }

Istruction `x =- 1` is executed until `x > 0` returns `false`, in other words `x` is decremented until it becomes zero, then it comes out of the loop. It notice that `while` tests logic expression before executing relative istruction, so if `x` contains a negative number it's left unchanged.

`for` statement is very similar to while statement, but it accepts other three instructions as parameters: the first must be expression or assignment executed before entering into block, the second a logic expression (like in while statement) whereas the third again an expression or assignment (called *step* istruction) executed before control. These parameters are separated by `;`. This statement:

    for(x = 0; x < 10; x =+ 1){
     println(x);
    }

is equivalent to

    x = 0;
    while(x < 10){
     println(x);
     x =+ 1;
    }

Variables declared inside for statement have limited visibility inside own statement, so cannot be used outside it.

### break and continue
Inside iteration statements (`while` and `for`) are available these instrucions:

* `break` Leaves immediately loop
* `continue` In while statement jumps execution to logic evauation, whereas in for statement to step istruction.