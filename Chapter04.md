Pointers in Go work a bit different from the pointers in C, C++. This chapter gives a breezy walkthru on what is in stores. A pointer stores the address of another variable. In that its a level of redirection from one variable to another. It would be vital to understand how pointers work before we study structs and interfaces.

Declaring pointers
----
Just like any other declaration but with `*` before the data type indicates to the compiler that we wouldnt want a variable but a pointer to a variable.

```go
package main

import (
	"fmt"
)

func main() {
	someRnd := 255
	var ptrToRnd *int = &someRnd
    fmt.Printf("Type of ptr is %T\n", ptrToRnd)
    // if we instead of dereferencing the pointer, just spit out the value of the pointer it'd only an address to another variable.
	fmt.Println("address that it points to is", ptrToRnd)
}
```

```
Type of a is *int
address of b is 0x1040a124
```

Zero value of the pointer, new pointer
----
Zero value of a pointer is `nil` it denotes it hasn't got any address of a variable. Nil pointers cannot be redirected or queried for their values. They can only be compared to the `nil` value.

```go
package main

import (
	"fmt"
)

func main() {
	notNilPtr  := 25
	var b *int
	if b == nil {
		fmt.Println("b is", b)
		b = &notNilPtr
		fmt.Println("b after initialization is", b)
	}
}
```
```
b is <nil>
b after initialisation is 0x1040a124
```

Its possible to create a pointer using the `new` function. Go creates a pointer to the specified type, and assigns a zero value of the type that it points to. Its intuitive to think `new` function would create a `nil` pointer of the type, but contrary to that it does create a pointer and assigns zero value of the datatype it points to.

```go
package main

import (
	"fmt"
)

func main() {
	size := new(int)
	fmt.Printf("Size value is %d, type is %T, address is %v\n", *size, size, size)
	*size = 85
	fmt.Println("New size value is", *size)
}
```

```
Size value is 0, type is *int, address is 0x414020
New size value is 85
```

De-referencing a pointer
----

Dereferencing a pointer means accessing the value of the variable to which the pointer points. *a is the syntax to deference a.

```go
package main
import (  
    "fmt"
)

func main() {  
    b := 255
    a := &b
    fmt.Println("address of b is", a)
    fmt.Println("value of b is", *a)
}
```

Passing a pointer to & from a function 
-----

It is perfectly legal for a function to return a pointer of a local variable. The Go compiler is intelligent enough and it will allocate this variable on the heap.The behaviour of this code is undefined in programming languages such as C and C++ as the variable `i` goes out of scope once the function hello returns. But in the case of Go, the compiler does an escape analysis and allocates i on the heap as the address escapes the local scope. Hence this program will work and it will print:

```go
package main

import (
	"fmt"
)

func change(val *int) {
	*val = 55
}
func hello() *int {
	i := 5
	return &i
}
func main() {
	a := 58
	fmt.Println("value of a before function call is",a)
	b := &a
	change(b)
	fmt.Println("value of a after function call is", a)

    d := hello()
	fmt.Println("Value of d", *d)
}
```

Use slices instead of array pointers 
----

When you want to make changes to items in an array its possible to send a pointer of an array to the function and get it modified. __But that is not the idiomatic way of doing things in Go, use slices instead to achive the same.__

```go
package main

import (  
    "fmt"
)

func modifySlc(slc []int) {
    slc[0] = 90
}

func modify(arr *[3]int) {
	(*arr)[0] = 90
    // or its also equivalent to saying 
    // arr[0] = 90
}

func main() {  
    a := [3]int{89, 90, 91}
    modify(&a)
    fmt.Println(a)

    //  now using slices 
    modifySlc(a[:])
    fmt.Println(a)
}
```


No pointer arithmetic in Go
-----
Following code does not compile and would result in a compilation error.

```go
package main

func main() {
	b := [...]int{109, 110, 111}
	p := &b
	p++
}
```
Go does not support pointer arithmetic which is present in other languages like C and C++.