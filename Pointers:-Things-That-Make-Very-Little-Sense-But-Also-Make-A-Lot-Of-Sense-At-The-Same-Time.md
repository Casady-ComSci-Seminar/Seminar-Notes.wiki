Pointers:
* Holds the address of a variable or holds the address of a memory whose variables can be accessed. 
* To access address of a variable to a pointer one can use the operator & that returns the address of that variable. Example: &peolpe gives us address of variable peolpe.
* There is also the *. This used for two operations. The first is to declare a pointer variable. In C/C++ you need to have a * in front of a pointer variable or else you die a slow and painful death where you die. The second way is to access a value at an address. Using the * it returns the value of the variable located at the specific memory address.
* NOTE: You cant add pointers because adding memory addresses makes no sense you fool.
* However, a pointer may be: incremented ( ++ ), decremented ( — ), an integer may be added to a pointer (+ or +=), or an integer may be subtracted from a pointer ( – or -= ). 
* If you subtract two pointers you can get the offset between their two addresses.
* An array name acts like a pointer constant. The value of this pointer constant is the address of the first element. For example, if we have an array named peolpe then peolpe and &peolpe[0] can be used interchangeably.

[Quiz Over Pointers For Fun](https://www.geeksforgeeks.org/c-language-2-gq/pointers-gq/.)

Quiz and Helpful Info From: https://www.geeksforgeeks.org/pointers-in-c-and-c-set-1-introduction-arithmetic-and-array/

(You wont actually die if you don't put a * before a pointer)