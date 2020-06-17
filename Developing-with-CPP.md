# Developing with CPP
- Here, we will explain topics and try to clarify doubts or common mistakes that we have already seen;
- There are much more complete references (like the [CppCoreGuidelines](https://github.com/isocpp/CppCoreGuidelines)), but the intention of the page is to provide guidance on **what is essential for the development of our software**;

<p align="center">
  <img alt="thinking" height="300" src="https://media.giphy.com/media/xUPGcz2H1TXdCz4suY/giphy.gif">
</p>

## Topics

### If you are coming from C, it is important to know that...
As described by [GeeksForGeeks](https://www.geeksforgeeks.org/difference-between-c-and-c/):

> -  Both the languages have a similar syntax;
> - Code structure of both the languages are same;
> - The compilation of both the languages is similar;
> - They share the same basic syntax. Nearly all of C’s operators and keywords are also present in C++ and do the same thing;
> - C++ has a slightly extended grammar than C, but the basic grammar is the same;
> - Basic memory model of both is very close to the hardware;
> - Same notions of stack, heap, file-scope and static variables are present in both the languages; 

Basically, it means that most of the time, you will be able to use only your knowledge of C;

> 	- C++ can be said a superset of C. Major added features in C++ are [Object-Oriented Programming](https://www.geeksforgeeks.org/object-oriented-programming-in-cpp/), [Exception Handling](https://www.geeksforgeeks.org/exception-handling-c/) and rich C++ Library.

In other words, and with a great abstraction, what has changed from C to C++?
#### Now, we are allowed to *put methods inside structs*, in addition to the variables previously accepted in C:
- But, from now on, we will call structs as classes. **class** is a keyword that does not exist in C, just in C++;
- And since we can have methods inside a class, it's possible to set the visibility of those methods (and variables) in three different ways:
	- **public**: Any class can refer to the field or call the method;
	- **private**: Only the current class will have access to the field or method;
	- **protected**: Only the current class and subclasses of this class will have access to the field or method;
- The only difference between a 'class' and a 'struct' in C++ is that structs have default **public** members and bases and classes have default **private** members and bases;
```cpp
/*
In C++, all struct/union/enum/class declarations
act like they are implicitly `typedef`'ed, as long as the
name is not hidden by another declaration with the same name.
It means that:
*/

typedef struct Point {
  int x, y;
};

// or

struct Point {
  int x, y;
};

// or

class Point {
 public:
  int x, y;
};

// are exactly the same
```
- Since the both keywords means the same, can be useful
use structs as plain-old-data structures without any class-like features, and using classes as aggregate data structures with private data and member functions;
- *You can read more about this discussion [here](https://arduino.stackexchange.com/questions/658/what-overheads-and-other-considerations-are-there-when-using-a-struct-vs-a-class) and [here](https://stackoverflow.com/questions/612328/difference-between-struct-and-typedef-struct-in-c/612476#612476);*
```cpp
// And since we're in C++, is possible to add methods like:

class Point {
 public:
  int x, y;
  
  int sumXandYCoordinates() {
    return x + y;
  }
};

// or overload operators:

class Point {
 public:
  int x, y;
  
  int sumXandYCoordinates() {
    return x + y;
  }
  
  Point operator + (Point other) {
    // ...
  }
};

// An example of usage with the string class:
std::string str = "robo-cin"; // you can read about the ':: operator' above;
str.substr(5, 3); // = "cin"
```
- *About operator overloading [here](https://www.tutorialspoint.com/cplusplus/cpp_overloading.htm);*
- Important topics to undestand:
	- [Constructors](https://www.geeksforgeeks.org/constructors-c/);
	- [C++ string class](https://stackoverflow.com/questions/1287306/difference-between-string-and-char-types-in-c);
	- [Nested types](https://en.cppreference.com/w/cpp/language/nested_types);

#### Namespaces:
```cpp
using namespace std;
```
- You probably have seen it at the beginning of codes. Or the syntax above:
```cpp
std::cout << 1 << '\n';
// std::cout is the standard way to output values in C++
// It's equivalent to printf in C

std::vector<int> v = {1, 2, 3};
// The syntax used with '<' and '>' refers to templates
// and will be explained below

// The initialization with '{' and '}' can be used with any
// type/struct/class... since C++11
```
- The `::` (scope resolution) operator is used to qualify hidden names so that you can still use them. It's with this operator that we can access methods and variables belonging to a namespace;
- *About C++'s standard input output [here](http://www.cplusplus.com/doc/tutorial/basic_io/);*
- *About C++'s list initialization [here](https://en.cppreference.com/w/cpp/language/list_initialization);*
- Basically, namespaces provide a method for preventing name conflicts in large projects. The "using" keyword can be used to say that a method or a namespace is the predominant:
```cpp
// before:
int x = 42;
std::cin >> x;
std::cout << x << '\n'; // output: 42

// after:
using std::cin;
using std::cout;

int y = 7;
cin >> y;
cout << y << '\n'; // output: 7

// ...

using std::cin, std::cout; // comma-separated list in using-declaration is available since C++17
```
- But, in projects, [avoid using the entire namespace in a global scope](https://www.geeksforgeeks.org/using-namespace-std-considered-bad-practice/);
- In this way, you can have functions that have the same name, belonging to different namespaces, doing different things, like:
```cpp
namespace first_space {
  void func() { std::cout << "Inside first_space" << std::endl; }
}

namespace second_space {
  void func() { std::cout << "Inside second_space" << std::endl; }
}

int main() {
  first_space::func();      // output: "Inside first_space"
  second_space::func();     // output: "Inside second_space"
  // ...
  using first_space::func;
  func();                   // output: "Inside first_space"
  return 0;
}
```
- Different from structs/classes/unions..., you can open the same namespace in different files;
- Is possible to declare nested namespaces:
```cpp
namespace Q {
  namespace V { // V is a member of Q, and is fully defined within Q
    //...
  }
}

// ...

namespace Q::V { // C++17 alternative to the above lines
  // ...
}
```
-  *You can read more about namespaces [here](https://www.tutorialspoint.com/cplusplus/cpp_namespaces.htm) and [here](https://en.cppreference.com/w/cpp/language/namespace);*

#### Boolean primitive type:
- In C, if you include the header `<stdbool.h>` you will have the same, but in C++ it's not necessary;
- *You can read more about [here](https://www.learncpp.com/cpp-tutorial/boolean-values/);*

#### Reference Variables:
- It can be a quick confuse:
```cpp
int x = 0;
int &y = x;             // declaring a reference
++y;
std::cout << x << '\n'; // output: 1
```
- References are the third basic type of variable that C++ supports. A **reference** is a type of C++ variable that acts as an alias to another object or value;
- References are often confused with pointers but three major differences between references and pointers are:
	- You cannot have NULL references. You must always be able to assume that a reference is connected to a legitimate piece of storage:
```cpp
int *ptr = nullptr; // ok
int &ref = nullptr; // compilation error
```
- - Once a reference is initialized to an object, it cannot be changed to refer to another object. Pointers can be pointed to another object at any time:
```cpp
int value1 = 1;
int value2 = 2;

int *ptr = value1;
int &ref = value1; // In this context, the ampersand does not mean “address of”, it means “reference to”

ptr = &value2; // ok
ref = &value2; // error: invalid conversion from ‘int*’ to ‘int’
```
- - A reference must be initialized when it is created. Pointers can be initialized at any time:
```cpp
int *ptr; // ok
int &ref; // error: ‘ref’ declared as reference but not initialized
```
-
	- References make more sense when used in functions:
```cpp
void sumToPointer(int *lhs, int rhs) {
  *lhs += rhs;
}

void sumToReference(int &lhs, int rhs) {
  lhs += rhs;
}

// the two functions above does the same thing.

int main() {
  int a = 10, b = 20;
  
  sumToPointer(nullptr, b);   // runtime error
  sumToReference(nullptr, b); // compilation error
  // ...
  sumToPointer(a, b);  // error: invalid conversion from ‘int’ to ‘int*’
  sumToReference(a, b); // ok, 'a' will store 'a + b'
  //...
  sumToPointer(&a, b);   // ok, 'a' will store 'a + b'
  sumToReference(&a, b); // error: cannot bind rvalue ‘(int)(& x)’ to ‘int&’
  return 0;
}
```
- Use references when you can, and pointers when you have to. Pointers make things harder to follow/read, less safe and far more dangerous manipulations than any other constructs;
- **Pass by Value x Pass by Reference**:
	-   **Pass by Value:**
	    -   The local parameters are copies of the original arguments passed in;
	    -   Changes made in the function to these variables do not affect originals;
	-   **Pass by Reference**
	    -   The local parameters are references to the storage locations of the original arguments passed in;
	    -   Changes to these variables in the function  **will**  affect the originals;
	    -   No copy is made, so *overhead of copying (time, storage) is saved*;
	- It means that:
		- There are situations where you don't modify the input, but you still need an internal copy of the input, and then you may as well take the arguments by value;
		- If you pass large objects as function parameters by value, there could be a very real performance drop that is solved by passing them as references. Also, you can modify the objects inside functions if you pass them by reference instead of by value;
```cpp
// Remember that:

void byValue(HeavyStructure a, HeavyStructure b) {
	// ...
}

void byReference(HeavyStructure &a, HeavyStructure &b) {
	// ...
}

// If you execute the first one a lot of times, you probably will
// lost performance in your program.
// (but if you're sure, no problem, can be necessary ;) )
```
- **Pass By Const Reference**:
	- `const` tells the compiler that a variable or method is immutable. This helps the compiler optimize the code and helps the developer know if a function side effects. Also, using `const &` prevents the compiler from copying data unnecessarily, and it's possible to use with temporary variables;
	- See more [here](https://www.learncpp.com/cpp-tutorial/6-11a-references-and-const/);

- *You can read more about references [here](https://www.learncpp.com/cpp-tutorial/611-references/) and about when to use [here](https://stackoverflow.com/questions/7058339/when-to-use-references-vs-pointers);*

#### The way that you allocate a new pointer:
- `new` and `delete` came to solve some small problems, for example:
	- `malloc`  is not type safe in any meaningful way. In C++ you are required to cast the return from  `void*`:

```cpp
#include <cstdlib>

struct foo {
  double d[5];
}; 

int main() {
  foo *f1 = malloc(1); // error, no cast
}
```
- *You can read more about [here](https://stackoverflow.com/questions/184537/in-what-cases-do-i-use-malloc-and-or-new);*

#### More reserved keywords:
- `friend`, `typeid`, `final`, `override`, ...;
- You can check them all [here](https://en.cppreference.com/w/cpp/keyword);

#### Iterators:

#### And a loooooot of others differences;
- [lambda](https://en.cppreference.com/w/cpp/language/lambda), [exception handling](https://en.wikipedia.org/wiki/Exception_handling), ...
- C++ is a very broad language, with numerous libraries and features. As was said at the beginning, we are focusing on what is essential, but it is worth looking for more tools;
- Some features will be explained in larger topics because from now on they may not be doubts only for those who came from C;

### More About Classes

### Polymorphism

### Parallelism
- Explained on the page about [[Qt]];


### Templates
Classes or functions written using templates are a generic model with its defined methods and constructors where for each instance in the code based on pattern matching with this model the compiler at compile time creates a
version of the ported code for that instance.
- Typename: generic type that will be formed by the compiler according to the pattern matching of each instance, assuming the type passed in the instantiation. If the type passed is not defined for any operator in a method / function when calling it, we will have a runtime error in that line.
- class: When using this keyword in this context we are only restricting that the generic type received will be a class, but we do not say anything about its form, the idea is to make the base code less abstract.

```cpp
template <typename T> T myMax(T x, T y){return (x > y)? x: y;}

typedef struct Point{
   int x;
   int y;
};

int main() 
{ 
  cout << myMax<int>(3, 7) << endl;  // Instance where myMax operating with int 
  //internally the compiler formats the function called in:
  //int myMax(int x, int y) 
  //   return (x > y)? x: y;

  cout << myMax<double>(3.0, 7.0) << endl; // Instance where myMax operating with double
  cout << myMax<char>('g', 'e') << endl;   // Instance where myMax operating with char

  Point p1 = {1,1};
  Point p2 = {1,99};
  cout << myMax<Coord>(p1, p2).x << endl;   // Instance where myMax operating with type Point
  //internally the compiler formats the function called in:
  //Point myMax(Point x, Point y) 
  //   return (x > y)? x: y;
  // If the Point type has the '>' operation defined, the function will work normally, but we have not defined this how 
  // this operator should behave in our struct, COMPILER ERROR!!!

  return 0; 
}
```
- The use of templates combined with classes and the use of typename allows a new level of minimization of repeated code, facilitating changes, corrections and contributing to the coherence of more complex projects.

*You can read more about Templates [here](http://www.cplusplus.com/doc/oldtutorial/templates/) and [here](https://www.programiz.com/cpp-programming/templates);*
### Singleton
> Written with [StackEdit](https://stackedit.io/).