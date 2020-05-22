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
- And since we can have methods inside a class, it's possible to set the visibility of those methods (and variables) in three different ways:
	- **public**: Any class can refer to the field or call the method;
	- **private**: Only the current class will have access to the field or method;
	- **protected**: Only the current class and subclasses of this class will have access to the field or method;
- The only difference between a class and a struct in C++ is that structs have default public members and bases and classes have default private members and bases:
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
- *You can read more about references [here](https://www.learncpp.com/cpp-tutorial/611-references/);*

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

#### And a loooooot of others differences;
- [lambda](https://en.cppreference.com/w/cpp/language/lambda), [exception handling](https://en.wikipedia.org/wiki/Exception_handling), ...
- C++ is a very broad language, with numerous libraries and features. As was said at the beginning, we are focusing on what is essential, but it is worth looking for more tools;
- Some features will be explained in larger topics because from now on they may not be doubts only for those who came from C;

### More About Classes

### Polymorphism

### Parallelism
- Explained on the page about [[Qt]];

> Written with [StackEdit](https://stackedit.io/).
