### Zero values
```go
package main

import "fmt"

func main() {
	var i int
	fmt.Printf("int: %d\n", i) // int: 0
	var f float64
	fmt.Printf("float: %f\n", f) // float: 0.000000
	var s string
	fmt.Printf("string: '%v'\n", s) // string: ''
	var b bool
	fmt.Printf("bool: %t\n", b) // bool: false
	var a interface{}
	fmt.Printf("any: %v\n", a) // any: <nil>
	var sl []interface{}
	fmt.Printf("slice: %v\n", sl) // slice: []
	var sli []interface{} = make([]interface{}, 2)
	fmt.Printf("slice init: %v\n", sli) // slice init: [<nil> <nil>]
}
```