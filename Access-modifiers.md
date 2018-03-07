Sometimes it wants to avoid or limit accesses to a field because that field may contain critical data. Accesses modifiers manage accesses to it:

 1. `shadow` prevents other modules from accessing field;

 1. `read` prevents only from writing it, not reading.

So our IntArray type becomes:

```
type IntArray{
 read int len;
 shadow pt pointer;//Punta alla memoria dell'array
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