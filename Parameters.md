In spite of other programming languages, Meucci allows to access fields with parameters. Consider `IntArray` type, an array of integer numbers. If you need to access data you need an integer parameter (called in this case index). To specify access parameters of field you should:

 1. write after field name parameters types in order, separated by commas and enclosed by square brackets;

 1. write *both* access functions with this parameters in the same order and before write parameter of `set` function

This is pseudo code of `IntArray` type:

```
type IntArray{
 int len;
 pt pointer;//Punta alla memoria dell'array
 ghost int elem[int]{
  int get(int index){
   if((index >=0) && (index < len)){
    'returns element'
   }
   else
    return 0;
  }
  void set(int val, int index){
   if((index >=0) && (index < len)){
    'sets element to var'
   }
  }
 };
 end(){
  'frees space'
 };
}
constructor IntArray initIntArray(int len){
 'allocates space'
}
```

You use square brackets also to access that field:

```
IntArray array = :new initIntArray(5);
array.elem[3] = -34;
int v = array.elem[2 + 1]; // v == -34
```