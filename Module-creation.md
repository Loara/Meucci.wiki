## Module creation
Every operation, function or type has to be contained in some module, and in every file can be one and only one module. To create a module it uses `modulo` keyword, followed by its name and body (containing functions and types) enclosed by curly brackets.

    modulo Mode{
    ...
    ...
    }

## Importing modules
Any module can import functionalities (functions, operations, types, ...) from other modules, simply importing them. In order to import modules it's necessary to have, other than libraries containing codes, its *importation file* (ending with .in or .tin) generated during compilation. These files have to be in a well-known place by compiler.

It uses `depends` keyword to tell compiler which modules import, separated by commas.

    modulo Mode depends Mod1, Mod2, Mod3{
    ...

🔴 If Mod1 imports Mod2 that imports Mod3 then Mod1 **doesn't automatically import** Mod3 and you need to specify it in Mod1 declaration. If you want that some modules importing Mod2 import also Mod3 you need to use `public` keyword before each module that must be automatically imported:

    modulo Mod2 depends A, public Mod3, public B, C

All modules importing Mod2 will import also B and Mod3 modules, but not A and C.

In order to understand public dependency the following lines

    modulo A
    modulo B
    modulo C
    modulo D depends A, public B, public C
    modulo E depends D, public C
    modulo F depends E
    modulo G depends public D
    modulo H depends G

are respectively equivalent to

    modulo A
    modulo B
    modulo C
    modulo D depends A, public B, public C
    modulo E depends D, B, public C
    modulo F depends E, C
    modulo G depends public D, public B, public C
    modulo H depends G, D, B, C

