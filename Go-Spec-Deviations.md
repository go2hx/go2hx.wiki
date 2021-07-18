## Language spec


No support for [builtin println or print](https://golang.org/ref/spec#Bootstrapping) "These functions are documented for completeness but are not guaranteed to stay in the language." The compiler converts them to their fmt forms (fmt.Println)

GoArrays on the Haxe side don't hold the length in the type and therefore are not typed checked in the same way at compile time.

Pointer addresses are not supported and are either 0 if null/nil or 1 if not.

## Runtime

Unsafe pointer arithmetic is not supported and GoUintptr is an abstract of an underlying type of Dynamic that can cast into a number.

Runtime profiler and garbage collector functions are not supported.

cgo is not supported.




