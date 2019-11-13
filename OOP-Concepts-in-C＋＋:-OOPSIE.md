# **Abstraction:**
Abstraction in C++ takes a similar form to the Abstraction in Java, though notably it's actually easier to utilize because most C++ files require a header file that contains method stubs anyway. Thus those same method stubs can be utilized in multiple files. This will be addressed further in the Inheritance section due to their similarities in the C++ framework.

# **Polymorphism:**
C++ seamlessly integrates Polymorphism in a way that functions identical to Java, with the only caveat for not accepting separate definitions being that their calls must be different in regards to input variables, lest the user simply wishes to rename one of the methods.

# **Inheritance:**
Inheritance is also fairly easy to utilize, as one can just include the desired files in the cpp with the code as well as incorporate them through the compiler as one needs them.

# **Encapsulation:**
Encapsulation is classically used as a way to wrap up data into a class with methods that can utilize said data, thus preventing the program to have to deal with numerous floating bits of code or a gigantic megafile containing every aspect of the project at once. Also incorporated into this idea is the concept of data hiding, which hides data behind the private wall and only allows it to be accessed via getter and setter methods (further requiring the encapsulation of all such methodology in a unified location separate from the masses, preventing an overload of memory requirements). 

In C++ specifically, the user must be consistently creating _new_ objects and deleting that which they do not need using deconstructors to avoid an overflow, since C++ does not self-detonate like Java.