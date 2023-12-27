Pointers in Go work a bit different from the pointers in C, C++. This chapter gives a breezy walkthru on what is in stores. A pointer stores the address of another variable. In that its a level of redirection from one variable to another. 

Declaring pointers
----

```go
package main

import (
	"fmt"
)

func main() {
	b := 255
	var a *int = &b
    fmt.Printf("Type of a is %T\n", a)
	fmt.Println("address of b is", a)
}
```

```
Type of a is *int
address of b is 0x1040a124
```

Zero value of the pointer, new pointer
----
Zero value of a pointer is `nil` it denotes it hasnt got any address of a variable. Nil pointers cannot be redirected or queried for their values. They can only be compared to the `nil` value.

```go
package main

import (
	"fmt"
)

func main() {
	a := 25
	var b *int
	if b == nil {
		fmt.Println("b is", b)
		b = &a
		fmt.Println("b after initialization is", b)
	}
    
}
```
```
b is <nil>
b after initialisation is 0x1040a124
```

Its possible to create a pointer using the `new` function. Go creates a pointer to the specified type, and assigns a zero value of the type.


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
