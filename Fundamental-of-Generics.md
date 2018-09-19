An interface or class may be declared to take one or more **type parameters**, which are written in angle brackets and should be supplied when you **declare** a variable belonging to the interface or class or when you **create** a new instance of a class.

Without generics the type parameters are omitted, but you **must explicitly cast** whenever an element is extracted from the list.

Generics implemented by erasure because the types List<..> are all represented at run-time by the same type, List. **The process erases type parameters but adds casts.**

Cast-iron guarantee: the implicit casts added by the compilation of generics never fail.

* keeps things simple
* keeps things small

`new ArrayList<String>()`
allocates a list, but doesn't store in the list any indication of the type of its elements.
Java reifies (to turn an idea or abstract thought into something that has a physical existence) array component types but doesn't  reify list element types.

## Boxing and Unboxing
char-Character
Type parameters must always be bound to reference types, not primitive types.

One subtlety (the quality of being complicated, delicate, or difficult to notice, often in a skilful or attractive way) of boxing and unboxing is that == defined differently on primitive and on reference types.
```
List<Integer> bigs = Arrays.asList(100,200,300);
assert sumInteger(bigs) == sum(bigs); //unboxing causes values to be compared int types
assert sumInterger(bigs) != sumInteger(bigs); //comparing different objects in heap
```

The value may be cached. 
Caching is required when boxing an int or short value between -128 and 127, a char value between '\u0000' and '\u007f', a byte, or a boolean and caching is permitted (allowed) when boxing other values.

It is clearer and cleaner to use `equals` rather then == to compare values of reference type.

## Generic Methods and Varargs

Ex. method that recieves an array and transforms it to list
```
class Lists {
   public static List<T> toList(T[] arr){
     List<T> arrayList = new ArrayList<T>();
     for (T element : arr){
       arrayList.add(element);
     }
     return arrayList;
   }
}
```




