Program structure
----



Names
----
Names of functions, variables, constant, types, statement labels, packages follow a simple rule. - name begins with a UTF-8 letter or an underscore and may have number of additional letters, digits and underscores. Also since Golang is case sensitive - `heapSort and HeapSort` are entirely different names

Go has about 25 `keywords` and those cannot be used as names when you program.

```
break       default     func        interface       select
case        defer       go          map             struct
chan        else        goto        package         switch
const       fallthrough if          range           type
continue    for         import      return          var
```

In addition to the keywords, Go also has predeclared names - these are not reserved and you can have these names but its strictly bound to context. Beware as this might also lead to a lot of confusion. 

```
Constants:      true, false, iota, nil
Types    :      int, int8, int32, int64
                uint8, uint16, uint32, uint64,
                float32, float64, complex128, complex64
                bool, byte, rune, string, error
Functions:      make, len, cap, new, append, copy, close, delete,
                complex, real, imag, panic, recover
```

If a name appears inside the function/package its local(lifecycle) to that function, but can also be accessed from the outside. The way to protect it is by case of the first letter in the name. Example: const declared as `delay` inside a package is private to the package and no other external package can see it. while the same constant declared as `Delay` would mean external packages can access it. 

Conventionally - Go prgrammers use short, very short names : though there is no limit as to how long the name could be. Its quite normal to have `i` as the index of the loop and not `index`

Also Go programmers prefer camel case when forming names with 2 or more words. Also acronyms are all caps!

Preferred

- :heavy_check_mark: QuoteRuneToASCII
- :heavy_check_mark: quoteRuneToASCII

Not preferred
- :x: quote_rune_toASCII
- :x: QuoteRuneToAscii