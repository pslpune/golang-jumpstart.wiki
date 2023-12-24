## Arrays, slices, maps & structs

Now things are getting a bit serious, slices and maps are used quite frequently in all real world solutions. While structs is as far as Go can venture into Object oriented programming. All the above programming constructs will be vital for your understanding of the language.

Arrays
----
Arrays is an aggregate of elements of the same type. Go does not allow mixing of types in an array. Plus the Go compiler will always need the size of the array before runtime. Henc `[n]T` denotes an array of size n having elements of type T.

```
[3,4,5,6,7,8] // valid rray 
[bool, "niranjan", 3] // this aggregation is not regarded as array

```

```go
package main

import (
	"fmt"
)

// this has array of int with size 4 elements.
func main() {
	var a [4]int 
	fmt.Println(a)
}
```
```
[0 0 0 0]
```

Next question - can you change the elements of an array given the index  ?
YEs! - but please note that the indices for the array starts at 0

```go
package main

import (
	"fmt"
)


func main() {
	var a [4]int 
	a[0] = 12 
	a[1] = 78
	a[2] = 50
    // we do not modify the 4th element of thearray to demonstrate there isnt something called undefined in arrays.
    // All the elements if not exclusively assigned would still have the zero value.
	fmt.Println(a)
}
```

```
[12 78 50 0]
```

Creation of arrays with shortt hand declaration is also possible.

```go
package main 

import (
	"fmt"
)

func main() {
	a := [3]int{12, 78, 50} // short hand declaration to create array
	fmt.Println(a)
}
```
When initilizing notice how the elements are inside the `{}` braces. If the initilization expression has lesser elements than size - the remaining elements would then be initilized to 0 values. On the other side if we initialize with more values it would result in compile error.

```go
package main

import (
	"fmt"
)

func main() {
	a := [...]int{12, 78, 50} // ... makes the compiler determine the length
	fmt.Println(a)
}
```
With the `...` ellipsis we are indicating that arrays like need the compiler to refer to the elements in the initilization expression to know the size. The size of the array is part of the type declaration and there has to be a way for the compiler to determine it. - explicitly / implicitly

Arrays are value types
----

When one variable of type array is assigned to another variable of the same type, you get a copy of the underlying array. This denotes that arrays are value types as against the common belief that they are refernce types.

```go
package main

import "fmt"

func main() {
	a := [...]string{"USA", "China", "India", "Germany", "France"}
	b := a // a copy of a is assigned to b
	b[0] = "Singapore"
	fmt.Println("a is ", a)
	fmt.Println("b is ", b)	
}
```

```
a is [USA China India Germany France]
b is [Singapore China India Germany France]
```
As you can notice above, when `b` is assigned the value and then changed the first item in the array. Had this been a reference type assignment it woudl have changed the `USA` value to `Singapore` already. Below this you can notice arrays are passed by value as function parameters.

```go 
package main

import "fmt"

func changeLocal(num [5]int) {
	num[0] = 55
	fmt.Println("inside function ", num)

}
func main() {
	num := [...]int{5, 6, 7, 8, 8}
	fmt.Println("before passing to function ", num)
	changeLocal(num) //num is passed by value
	fmt.Println("after passing to function ", num)
}
```

```
before passing to function  [5 6 7 8 8]
inside function  [55 6 7 8 8]
after passing to function  [5 6 7 8 8]
```

Length of an array
----

```go
package main

import "fmt"

func main() {
	a := [...]float64{67.7, 89.8, 21, 78}
	for i := 0; i < len(a); i++ { //looping from 0 to the length of the array
		fmt.Printf("%d th element of a is %.2f\n", i, a[i])
	}
}
```

```
0 th element of a is 67.70
1 th element of a is 89.80
2 th element of a is 21.00
3 th element of a is 78.00
```

Getting the length of an array is simple call to `len()` function. 

Multi dimensional arrays
----

```go
package main

import (
	"fmt"
)

func printarray(a [3][2]string) {
	for _, v1 := range a {
		for _, v2 := range v1 {
			fmt.Printf("%s ", v2)
		}
		fmt.Printf("\n")
	}
}

func main() {
	a := [3][2]string{
		{"lion", "tiger"},
		{"cat", "dog"},
		{"pigeon", "peacock"}, //this comma is necessary. The compiler will complain if you omit this comma
	}
	printarray(a)
	var b [3][2]string
	b[0][0] = "apple"
	b[0][1] = "samsung"
	b[1][0] = "microsoft"
	b[1][1] = "google"
	b[2][0] = "AT&T"
	b[2][1] = "T-Mobile"
	fmt.Printf("\n")
	printarray(b)
}
```

```
lion tiger 
cat dog 
pigeon peacock 

apple samsung 
microsoft google 
AT&T T-Mobile 
```


References
----

- [Arrays, slices, gobot tuitorial](https://golangbot.com/arrays-and-slices/)