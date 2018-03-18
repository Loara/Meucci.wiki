# Arrays
In Meucci there are two kinds of arrays: *static arrays* and *dynamic arrays*. A static array is an array with fixed length set at compile-time: it's represented by `StaticArray` class which has two template parameter, the first is a type template that fixes type of stored objects and the second a number template for its length.

```
type explicit StaticArray[typ T, num L 2]{
 T elem packed L;
}
constructor StaticArray[T, L] iniStaticArray[typ T, num L 2](){

}
```

Instead length of dynamic arrays is determined at run-time, in fact when you initialize a dynamic array you can set its length also from variables because it's a normal parameter and not a template. All dynamic arrays extends `Array` type which doesn't specify access functions making it very flexible, but if you need a working array you should use `DynArray` type because it manage also memory in which stores its elements.

```
type Array[typ T, typ N number]{
 read N length;
 ghost T elem[N]{
 };
}
constructor Array[T, N] iniArray[typ T, typ N number](N size){
 this.length = size;
}

type DynArray[typ T] extends Array[T, uint]{
 shadow pointer[T] memory;
 override T elem[uint]{
  T get(uint index){
   if(index < this.length){
    declare{
     pointer[T] val;
    }
    val=somma[T](this.memory, index);
    return val.el;
   }
   else{
    throw outOfBounds;
   }
  }
  void set(T va, uint index){
   if(index < this.length){
    declare{
     pointer[T] val;
    }
    val=somma[T](this.memory, index);
    val.el=va;
   }
  }
 };
 end(){
  free((pt)this.memory);
 };
}
constructor DynArray[T] iniDynArray[typ T](uint size){
 :super iniArray[T, uint](size);
 this.memory = (pointer[T])allocate(#SIZEOF2(T)*size);
}
```

# `gpacked` fields
With `ghost` modifier you can simulate access to a single field each time, but if you want to write or read more data at the same time (like data streams) you could use arrays. This method has an inconvenience:  when you read it a new instance of `Array` is created each time, so if you want to copy those data to an existing array you must create an array that is destroyed immediately after with high overhead.

`gpacked` modifier solve this problem: all fields declared `gpacked` has two access functions, like `ghost`, in this form:

```
gpacked T field{
 void get(Array[T, uint] par)
  ...
 void set(Array[T, uint] par)
};
```
that respectively write to or read from `par` array. Use `:=` in order to load or store values from or to array:

```
declare{
Array[T] ar;
}
...
ar := obj.field; //store values to ar, invoke get function
obj.field := ar; //load values from ar, invoke set function
```

You can use only dynamic array, not static. If you need to store or load values from it you must before convert it to `Array`.