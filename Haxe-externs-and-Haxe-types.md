Referencing a Haxe function in Go code requires ``#go2hx`` at the start of a comment block of the function followed by the module function name.

## Example

**main.go**
```go
package main
import "fmt"

func main() {
    data(10)
}

//#go2hx sub.Foo.data
func data(i int) {
    fmt.Println("Go",i)
}
```

**sub/Foo.hx**
```haxe
import stdgo.StdGoTypes;

function data(i:GoInt) {
  Sys.println("Haxe",i);
}
```

## Notes

* The module path is determined by the hxml config being used on the Haxe side for instance if ``-cp sub`` was included the extern config could be changed to ``//#go2hx Foo.data``
* argument name matching does not matter.
* argument types and return types in most cases should be mapped to the Haxe type of the Go type.

## Haxe type mapping

* Numbers x -> Go(x) ex: ``int`` -> ``GoInt``, ``uint8`` -> ``GoUInt8``
* ``[]int`` ->  `` Slice<Int> ``
* ``map[string][int]`` -> ``GoMap<String,Int>``
* ``[2]int`` -> ``GoArray<Int>``
* ``chan float32`` -> ``Chan<GoFloat32>``