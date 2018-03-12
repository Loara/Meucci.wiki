Like object-oriented programming languages, Meucci supports *single* inheritance. If you want to extend a type you'll put after supertype name `extends` keyword followed by subtype name:

```
type superT extends subT{
...
}
```

Supertype'll inherits all supertype fields, included access functions. If supertype is placed in a different module from subtype, it can't access shadow fields and could only load read fields.

## Supercostructors calling
When supertype is initialized there are some fields it couldn't be initialized (like shadow fields). To solve it it's need to call subtype constructor to initialize them with `:super` pseudo-operator that works in a similar manner of `:new` or `:static`, but it doesn't allocate memory but only initialize `this` object:

```
...
init(){
 :super superconstructor(...);
 ...
}
...
```

`:super` instruction may not be at first line of constructor, therefore it's strongly recommended to place it as first instruction. 

## override modifier
Supertype can modify access functions of inherited `ghost` (or `gpacked`) fields. To overwrite access functions of a field it's used memorization modifier `override` with the (possible) access modifier, then it writes only new access functions.

Obviously you can't overwrite shadow fields, and you can only overwrite get function of read fields.
