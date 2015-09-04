# C++

* Storage Class
* Variable Scope
* Standard Data Types
* Qualifiers
* Operators
* Conditional Statements
* Type Casting
* Array
* Pointers
* Functions
* Preprocessor Macros
* Main Function
* User-defined Data Type
* Inheritance
* Dynamic Memory Allocation
* Exception Handling
* Templates

***

## Storage Class
A storage class defines scope (visibility) and life-time of variables and functions within a Program. These specifiers precede the type that they modify.
### `auto`
The auto storage class is the default storage class for all local variables.

    {
        int year; // local variable within this code block
        auto int month; // same as above
    }

### `register`
The register storage class is used to define local variables that should be stored in a register instead of RAM. This means that the variable has a maximum size equal to the register size (usually one word) and it doesn't have a memory location.

    {
        register int  days; // local variable stored in register, used for fast access.
    }

The register should only be used for variables that require quick access such as counters. It should also be noted that defining 'register' does not mean that the variable will be stored in a register. It means that it MIGHT be stored in a register depending on hardware and implementation restrictions.

### `static`
### `extern`
### `mutable`
