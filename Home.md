Welcome to the Go-Programming-Language wiki!

					Go Programming Language

Variable Declarations:

Variable Declarations is of 3 categories:
a)	Declaration
b)	Initialization
c)	Assignment

Note: A variable which is already used, cannot be used for another value again.

1)	Shorthand Notation:
a.	Can be used inside the Functions.

2)	Variables:
a.	Zero Values
b.	Declaring the variables using “var”

3)	Type format Verb:
a.	%T

4)	Not preferred methods.


Initial Go commands:
-	Go
-	Go env
-	Go version
-	Go get
-	Go run – Runs the main.go file. If Go run is run on the package folder, it throws an error, as there is no main file to execute
-	Go build – It creates the binary file in the same folder where main.go exists.
-	Go install – If its run on the main.go file, it creates the binary under “bin” folder, if its run on a package, it creates the binary file in “pkg” folder.
-	Go clean – Cleans any unwanted binary files.
	

IDEs for Go:
-	Webstorm
o	Requires Golang Plugin - Paid
-	Atom
o	Requires Go plus plugin


Packages:
	Organize the code. Similar to organizing the folders.

Scope of Variables:
-	Levels of Scope
o	Universe
o	Package
o	File
o	Block

-	Read about “Declarations and Scope” in the Language Spec today

Anonymous Functions:
-	Function without a name

Blank Variable:

-	In Go, any identifier, we are declaring has to be used, or it gives an error message. While Programming, we may end up declaring some variable, but we may get some value for it or we may not get the value. Example: We write the try and catch block, where in we can receive the error, or we may not. In this case the blank identifier helps us with that. We declare it by using “-“.
