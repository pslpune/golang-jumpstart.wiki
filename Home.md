Index of topics
----

For PSL candidates in Pune who have decent exposure to programming, but are looking fwd. to get on the GoLang bandwagon. Since Go requires one to have shift in the mindset if from the C#, Javscript, python or similar background, this course is hence designed to be entirely hands-on. 
We would employ the piece-meal approach where we deal with topics and then subsequently do the hands on immediately following it, rather than reserving the hands-on as a addon at the last.

The course is followed by an assessment - where all the candidates would have to undergo a timeboxed handson test. For a selected few we then plan to also propose a project entailing an IoT prototype. A prototype of such nature would then have development on the complete stack - Hardware, Embedded, Cloudware, Web

| Topic       | Subtopics     | Chapter |
| ----------- | -----------  | ---------- |
| Preface/Intro | Origins of Go, Overview of a Go Project | 
| Program structure | Names, declaration, variables, assignments, types, packages, scopes| [Chapter-01](https://github.com/pslpune/golang-jumpstart/wiki/Chapter01)
| Basic data types | Integers, Floats, bool, strings, constants | [Chapter-02](https://github.com/pslpune/golang-jumpstart/wiki/Chapter02)
| Composite types | Arrays, slices, maps |[Chapter-03](https://github.com/pslpune/golang-jumpstart/wiki/Chapter03)
| Composite types ctd.. | pointers, structs |[Chapter-04](https://github.com/pslpune/golang-jumpstart/wiki/Chapter04)
| Functions | Declarations, recursions, multiple return values, errors, function values, anonymous functions, variadic functions, defer, panic & recover |
| Methods | declarations, pointer receivers, struct embedding, values & expressions, encapsulation | [Chapter-06](https://github.com/pslpune/golang-jumpstart/wiki/Chapter06)
| Interfaces | concept, interface types, interface satisfaction, type assertioons, type switches, Miscelleneous advice |
| Go routines & channels | concept, concurrency in go, demo, goroutines, channels, multiplexing, looping thru channels, cancellation & interrupts, handson|
| Packages & go tooling | Introduction, import paths, module declarations, blank imports, Go tool |
| Testing | go test tool, testing functions, coverage, benchmarking |
| Documentation | go doc tool |
| Assessment | A hands on timeboxed coding exercise to test your understanding |
| Live Project | Building a full stack live IoT prototype |

Tools and setup 
----

Apart from the local environment + VSCode (which is still, surprisingly) the defacto choice of most the developers, lecturer would be using [Github Codespaces](https://github.com/features/codespaces/) as that would agnostic of the location he is from. We encourage the students to also checkout [Go playground](https://go.dev/play/) or the  [Better Go Playground](https://goplay.tools/).  These are handier when it comes to get your hands dirty for the first time. Unless ofcourse you are a seasoned GoLang developer then in that case you shouldn't be in this classroom in the first place :smiley: 

Origins of GoLang
----
![](https://imgs.search.brave.com/Fd6_FknGGmF4bOUPC1Ga3rv3U_oaRO1r2yKOrwd4yas/rs:fit:860:0:0/g:ce/aHR0cHM6Ly93d3cu/ZnJlZWNvZGVjYW1w/Lm9yZy9uZXdzL2Nv/bnRlbnQvaW1hZ2Vz/L3NpemUvdzIwMDAv/MjAyMS8xMC9nb2xh/bmcucG5n)

[Go](https://go.dev/) was created as an attempt to provide a single language that combined __efficient compilation, efficient execution, and ease of programming.__ In the last few years, Go’s rise in popularity has demonstrated that it has definitely filled a need in the software development community. By the time you are done, you will have a solid understanding of how Go might be able to help you reach your goals.

[GoLang](https://go.dev/) was conceived in September 2007 by `Robert Greisemer, Rob Pike, Ken Thompson` all @ Google. The language was announced and became public `2009, November`. _The goals of the language was to become effective and efficient in compilation and execution and effective in writing reliable robusts programs._

![golang_origins](https://github.com/pslpune/learning-golang/assets/9498505/b4cd7857-c663-49dc-88e9-86ee49d02175)

Golang usecases
-----

Go is especially suitable to build 
1. Networked servers
2. Tools & systems for programmers
3. Machine learning applications
4. Internet of things applications

It actually become a replacement for _untyped dynamic scripting languages_, cause it balances `expansiveness & safet`y. In comparison to these languages

1. Go runs / compiles much faster
2. Suffers far few crashes due to unexpected type errors 
   
![Benefits of using Go](https://rickscloud.com/wp-content/uploads/2022/05/Go-Vs.-Python-3.jpg)

Golang ethos
-----

Go was actually borne out of frustration of several software systems @ Google that were suffering an `explosion of complexity.` - ofcourse this problem is in no way unique to Google, but as Rob Pike put it - `Complexity is multiplicative` fixing a problem by making one part of the system much more complex, slowly but surely adds complexity to other parts of the system. With a constant pressure to add features, edit code & ship code its easy to neglect simplicity.

Simplicity requires more work at the onset of the project and more discipline as we move ahead in the course of the project. With sufficient effort its possible to have a `good change` accomodate without comprimising `conceptual integrity` of the design.

Go project includes the __language itself, tools, standard libraries, and the radical idea of simplicity.__
If at all I had list the features of Go here are they 

1. :heavy_check_mark: Garbage collection 
2. :heavy_check_mark: Package system
3. :heavy_check_mark: First class functions [Stackoverflow](https://stackoverflow.com/questions/5178068/what-is-a-first-class-citizen-function)
4. :heavy_check_mark: Lexical scope [See here on stackoverflow](https://stackoverflow.com/questions/1047454/what-is-lexical-scope)
5. :heavy_check_mark: A system call interface
6. :heavy_check_mark: Immutable strings in which the text is generally encoded in UTF-8

You can see it has comparitvely less features, and is unlikely to add anymore.

If I had to list the features that __aren't__ offered :

1. :x:  Implicit numeric conversions
2. :x: Constructors / destructors
3. :x: Operator overloading 
4. :x: Default parameter values
5. :x: Inheritance 
6. :x: Generics
7. :x: Exceptions
8. :x: Macros
9. :x: Function annotations
10. :x: Thread local storage 

__The programming world is seemingly divided into 2 school of thoughts__

1. Attacking the problem from the __top__
2. Attacking the problem from the __bottom__

Thats just one more way of classifying the languages.

Languages that attack the problem from the top, deal with the problem at hand at its most complex manifestation, hence need more support from standard libraries & syntactic sugar around basic construct, consequentially a feature rich language - More often than not the libraries pack a lot more code than is required. But since the code is easier to grasp and maintain its much more popular. If you are tackling the problem at highest level the tools ought to be evolved.

While languages that attack the problem from the bottom need the programmer to have a sound understanding of lower level constructs but have to write much less code to achieve the same result. Such languages are also minimalist, offer simple syntax and less prone to the problems of dependencies. More experienced programmers tend to subscribe to this school of thought. It is found that such languages have far less frills & only provide features that are utmost necessary.

__Example__ : Lets say you had to make a chat server, Languages like C# would offer std libraries that can let you be agnostic to the lower level drudgeries (socket programmig, threads/thread pools), but do get a lot of code that is just frills and fancies from the libraries they are using. 
Go offers you more control letting you handle sockets and thread pools using language constructs instead of pre-written code. This makes Go code leaner but only if you know how to use those constructs!

Walkthru sample GoLang code
----

We need NOT get into the details of understanding what the code actually does, but this can help you see, firsthand the nature / structure of any golang project. The lecturer will take you thru all the sections one-by-one and help you build a mindmap of how a typical go code looks like.

References
-----

- [The Go Programming Language, Alan Donovan](https://imgs.search.brave.com/gAjIB_VvuxyTmEycG5oUeAK-aONAJUpBR5ihltD1I4w/rs:fit:860:0:0/g:ce/aHR0cHM6Ly9pLnBp/bmltZy5jb20vb3Jp/Z2luYWxzL2Y0LzY2/Lzc4L2Y0NjY3ODUw/MTBkMDlmNmI1YTNl/MDM3MGY3YTI1MWQ2/LmpwZw)
- [Concurrency in Go, Katherine Cox](https://imgs.search.brave.com/KgH5kmHz754_GWrpjz3aeHZ9Udp2B4bhkJd-4g1q6ZQ/rs:fit:860:0:0/g:ce/aHR0cHM6Ly93d3cu/ZHltb2Nrcy5jb20u/YXUvUGFnZXMvSW1h/Z2VIYW5kbGVyLmFz/aHg_cT05NzgxNDkx/OTQxMTk1Jnc9Jmg9/NTcw)
- [About Go Modules @Digital Ocean](https://www.digitalocean.com/community/tutorials/how-to-use-go-modules)
- [Packages in Go](https://www.digitalocean.com/community/tutorials/how-to-write-packages-in-go)
- [About runes, strings, bytes](https://go.dev/blog/strings)
- [Unicode map](https://www.ssec.wisc.edu/~tomw/java/unicode.html)
- [Arrays & Slices in Golang](https://golangbot.com/arrays-and-slices/)