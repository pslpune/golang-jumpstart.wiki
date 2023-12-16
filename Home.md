GoLang training, and the need of it :
----
![](https://imgs.search.brave.com/Fd6_FknGGmF4bOUPC1Ga3rv3U_oaRO1r2yKOrwd4yas/rs:fit:860:0:0/g:ce/aHR0cHM6Ly93d3cu/ZnJlZWNvZGVjYW1w/Lm9yZy9uZXdzL2Nv/bnRlbnQvaW1hZ2Vz/L3NpemUvdzIwMDAv/MjAyMS8xMC9nb2xh/bmcucG5n)

Go was created as an attempt to provide a single language that combined __efficient compilation, efficient execution, and ease of programming.__ In the last few years, Go’s rise in popularity has demonstrated that it has definitely filled a need in the software development community. By the time you are done, you will have a solid understanding of how Go might be able to help you reach your goals.

[GoLang]() was conceived in September 2007 by Robert Greisemer, Rob Pike, Ken Thompson all @ Google. The language was announced and became public 2009, November. _The goals of the language was to become effective and efficient in compilation and execution and effective in writing reliable robusts programs_


### Golang usecases:
-----

The programming world is seemingly divided into 2 school of thoughts

1. Attacking the problem from the __top__
2. Attacking the problem from the __bottom__

This is one way of classifying the languages. 
Languages that attack the problem from the top, deal with the problem at hand at its most complex manifestation, hence need more support from standard libraries & syntactic sugar around basic construct. - More often than not the libraries pack a lot more code than is required. But since the code is easier to grasp and maintain its much more popular. If you are tackling the problem at highest level the tools ought to be evolved and simpler to use.

While languages that attack the problem from the bottom need the programmer to have a sound understanding of lower level constructs but have to write much less code to achieve the same result. Such languages are also minimalist, offer simple syntax and less prone to the problems of dependencies. More experienced programmers tend to subscribe to this school of thought.

__Example__ : Lets say you had to make a chat server, Languages like C# would offer std libraries that can let you be agnostic to the lower level drudgeries (socket programmig, threads/thread pools), but do get a lot of code that is just frills and fancies (if you had to build a simple chat server
) from the libraries they are using. 
Go offers you more control letting you handle sockets and thread pools using language constructs instead of pre-written code. This makes Go code leaner but only if you know how to use those constructs!


![](https://imgs.search.brave.com/ggcU3-UFtqaSbS3-131L59YP0eX-YZEc9oX_uh2Pbx0/rs:fit:860:0:0/g:ce/aHR0cHM6Ly9kM2w5/YThtdm9hNmNsOC5j/bG91ZGZyb250Lm5l/dC93cC1jb250ZW50/L3VwbG9hZHMvc2l0/ZXMvMy8yMDIyLzA4/LzI1MjA0MDQ3L2lt/YWdlXzUtc2NhbGVk/LmpwZw)

Go is especially suitable to build 
1. Networked servers
2. Tools & systems for programmers
3. Machine learning applications
4. Internet of things applications

Its actually become a replacement for untyped dynamic scripting languages - because it balances expansiveness & safety. In comparison to these languages

1. Go runs / compiles much faster
2. Suffers far few crashes due to unexpected type errors 
   
![since its traditional to compare Go and Python](https://rickscloud.com/wp-content/uploads/2022/05/Go-Vs.-Python-2.jpg)

![Benefits of using Go](https://rickscloud.com/wp-content/uploads/2022/05/Go-Vs.-Python-3.jpg)

### Golang ethos:
-----

Go was actually borne out of frustration of several software systems @ Google that were suffering an `explosion of complexity.` - ofcourse this problem is in no way unique to Google, but as Rob Pike put it - `Complexity is multiplicative` fixing a problem by making one part of the system much more complex, slowly but surely adds complexity to other parts of the system. With a constant pressure to add features, edit code & ship code its easy to neglect simplicity.

Simplicity requires more work at the onset of the project and more discipline as we move ahead in the course of the project. With sufficient effort its possible to have a `good change` accomodate without comprimising `conceptual integrity` of the design.

Go project includes the __language itself , tools, standard libraries, and the radical idea of simplicity.__
If at all I had list the features of Go here are they 

1. Garbage collection 
2. Package system
3. First class functions [Stackoverflow](https://stackoverflow.com/questions/5178068/what-is-a-first-class-citizen-function)
4. Lexical scope [See here on stackoverflow](https://stackoverflow.com/questions/1047454/what-is-lexical-scope)
5. A system call interface
6. Immutable strings in which the text is generally encoded in UTF-8

![variable declared but not used](https://imgs.search.brave.com/WYs1MAHx7D1nL1lZbDdLWmWe3oQH7fxUczB90F4YiVk/rs:fit:860:0:0/g:ce/aHR0cHM6Ly9wcmV2/aWV3LnJlZGQuaXQv/YXZtOXZmdWppcXIz/MS5wbmc_d2lkdGg9/NjQwJmNyb3A9c21h/cnQmYXV0bz13ZWJw/JnM9NzUxYmE3OTlm/OTViMDMzODQ5ZTEx/MmYyODgzMzQzY2M1/MjVmMmMxZA)

You can see it has comparitvely less features, and is unlikely to add anymore.

If I had to list the features that aren't offered :


1. Implicit numeric conversions
2. constructors / destructors
3. Operator overloading 
4. Default parameter values
5. Inheritance 
6. Generics
7. Exceptions
8. Macros
9. Function annotations
10. Thread local storage 
    
### Introduction to the lecturer
------

![Middleagedprogrammer](https://imgs.search.brave.com/DmXkqKNZnLD5-ZJf27DxqGUd3xDZpzEvGP0jOcXWaC4/rs:fit:860:0:0/g:ce/aHR0cHM6Ly9wcmV2/aWV3LnJlZGQuaXQv/bWlkZGxlYWdlc29m/dHdhcmVkZXZlbG9w/bWVudGJlbGlrZS12/MC1udzNnb3ZhNXZp/dmIxLmpwZz93aWR0/aD02NDAmY3JvcD1z/bWFydCZhdXRvPXdl/YnAmcz0yNWU3YjNj/NWZkNTdjMjI2NDI2/ZDU5ZGJkN2UzZWFj/Njg2YjA0ZTE0)