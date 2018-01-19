## Functions and operations declaration
To define functions you have to write its return type (or `void` if it doesn't return data), followed by name and its parameters enclosed by parenthesis and separated by commas. Functions parameters are declared as if they are variables. Finally write function body enclosed by curly brackets.

### Return instruction
`return` instruction leaves from function and return control to calling procedure. It's followed by expression whose return value is returned to calling procedure, but if function hasn't return value you can use return instruction without any expression. If a function hasn't return value you can omit return instruction *at last line*.

Function declaration examples:

    ubute A(){
     return u1b;
    }

    int absoluteValue(int a){
     if(a >= 0)
      return a;
     else
      return - a;
    }

    void nothing(ushort a, ushort b){
     if(a < u200S)
      return;
     a =+ b;
    }

Operations are declared in the same manner of functions, remembering they can only have one or two parameters.

    long +-@ (long a, long b){
     ...
    }


Parameters in Meucci are always passed by value.