## Producing random float from negative to positive range?

```cpp
#include <math.h>
#include <stdlib.h>
#include <stdio.h>
float RandomNumber(float Min, float Max)
{
    return ((float(rand()) / float(RAND_MAX)) * (Max - Min)) + Min;
}
```

## Pointer vs reference variable:

* A pointer can be re-assigned:
```cpp
int x = 5;
int y = 6;
int *p;
p =  &x;
p = &y;
*p = 10;
assert(x == 5);
assert(y == 10); 
```
* A reference cannot, and must be assigned at initialization:
```cpp
int x = 5;
int y = 6;
int &r = x;
```
* A pointer has its own memory address and size on the stack (4 bytes on x86), whereas a reference shares the same memory address (with the original variable) but also takes up some space on the stack.

* A pointer is just a variable that holds a memory address
```cpp
int x = 0;
int &r = x; // r is an alias for x
int *p = &x;
int *p2 = &r;
assert(p == p2);
```
* Pointer can be assigned NULL directly, whereas reference cannot.
```cpp
int *p = NULL;
int &r = NULL; //<--- compiling error
```

## The Holy Modulus operator and programming practices: [Link](https://watchhogstories.wordpress.com/2008/08/11/coding-practices-the-modulus-operator/)

So a few rules to bear in mind which will help you use the operator in practice:-
* If a / n equals a whole number then a % n  always equals 0
* If a is less than n then a % n always equals a
* If a is greater than n then a % n always equals a value between 1 and n-1

