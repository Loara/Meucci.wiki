## Extern variables and initializer
Modules need often to store data they mustn't be destroyed after functions end or be passed to calling function. *Extern variables* are variables declared inside module but outside any function or type.

    modulo Mode{
     int vesterna1;
     ushort vest2;
     ...
     ...
    }

Every function or operation can access to extern variables of its own module, but other modules can't.

You can't perform a declaration-assignment for extern variables because there aren't stored inside any function, so there's the risk of using unclear data. You can use a special instruction block, called `static` block, that is executed once when module is loaded in memory:

    modulo Mode{
     int vesterna1;
     ushort vest2;
     static{
      vesterna1 = 0;
      vest2 = u3s;
     }
     ...
     ...
    }
