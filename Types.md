# Types

## direct value

> ### `<Int>`
> `<int>` is the most basic type in the vV language , used for "all" [*stack*](https://github.com/GuiWong/vV_apha/wiki/Missing-Page) operations.    
> it is a 32 bit unsigned[[*]](https://github.com/GuiWong/vV_apha/issues/1) value.

> ### `<Byte>`
> `<Byte>` is the 2nd direct value type added to vV. It stores an unsigned 8 bit value.

## structure type

> ### `<T>[]` (array of `<T>`)
> hold a set amount of `<T>` type var   
> access to single element is done via  "indexing" operand : ` [i]var ` --> get element at index i    
> array can have multiple dimensions: ` <T>[][][] `    
> Not fully indexing an Array ( ` <T>[][] var ` --> ` [i]var`  ) will result in a smaller array type.    
> Partial Indexing operation: ` [1:4]var ` "return" (cast to is more correct) an array form elem 1 to elem 4-1    

> ### Iterator
> Only Used for [i]I for now    
> may be implemented Later    


## reference type

> ### `(<T>)` (ref to a `<T>` typed var)    
> Holds the address of a var, not data    
> Impossible to set address from an `<Int>` value    
> Can only point to a variable via a var assignement operation    
