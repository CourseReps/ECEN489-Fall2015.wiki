# C++

* [Variable Scope & Life-time](https://github.com/CourseReps/ECEN489-Fall2015/wiki/Cplusplus#variable-scope--life-time)
* [Storage Class](https://github.com/CourseReps/ECEN489-Fall2015/wiki/Cplusplus#storage-class)
* [Standard Data Types](https://github.com/CourseReps/ECEN489-Fall2015/wiki/Cplusplus#standard-data-types)
* [Operators](https://github.com/CourseReps/ECEN489-Fall2015/wiki/Cplusplus#operators)
* [Conditional Statements](https://github.com/CourseReps/ECEN489-Fall2015/wiki/Cplusplus#conditional-statements)
* [Type Casting](https://github.com/CourseReps/ECEN489-Fall2015/wiki/Cplusplus#type-casting)
* [Arrays](https://github.com/CourseReps/ECEN489-Fall2015/wiki/Cplusplus#arrays)
* [Pointers](https://github.com/CourseReps/ECEN489-Fall2015/wiki/Cplusplus#pointers)
* [Functions](https://github.com/CourseReps/ECEN489-Fall2015/wiki/Cplusplus#functions)
* [Preprocessor Macros](https://github.com/CourseReps/ECEN489-Fall2015/wiki/Cplusplus#preprocessor-macros)
* [Main Function](https://github.com/CourseReps/ECEN489-Fall2015/wiki/Cplusplus#main-function)
* [User-defined Data Types](https://github.com/CourseReps/ECEN489-Fall2015/wiki/Cplusplus#user-defined-data-types)
* [Inheritance](https://github.com/CourseReps/ECEN489-Fall2015/wiki/Cplusplus#inheritance)
* [Dynamic Memory Allocation](https://github.com/CourseReps/ECEN489-Fall2015/wiki/Cplusplus#dynamic-memory-allocation)
* [Exception Handling](https://github.com/CourseReps/ECEN489-Fall2015/wiki/Cplusplus#exception-handling)
* [Templates](https://github.com/CourseReps/ECEN489-Fall2015/wiki/Cplusplus#templates)

***

## Variable Scope & Life-time
A scope is a region of the program and broadly speaking there are three places, where variables can be declared:
* Inside a function or a block which is called local variables,
* In the definition of function parameters which is called formal parameters.
* Outside of all functions which is called global variables.

Similarly, lifetime is the time duration where an object/variable is in a valid state.
###Local Variables
Variables that are declared inside a function or block are local variables. They can be used only by statements that are inside that function or block of code. Local variables are not known to functions outside their own. The lifetime of a local variable is only during the execution of function where the variable is declared.

### Global Variables
Global variables are defined outside of all the functions, usually on top of the program. The global variables will hold their value throughout the life-time of your program.They can be accessed by any function. That is, a global variable is available for use throughout your entire program after its declaration. The lifetime of a global variable is throughout the execution of the program.

[Go to Top](https://github.com/CourseReps/ECEN489-Fall2015/wiki/Cplusplus#c)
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
The static storage class instructs the compiler to keep a local variable in existence during the life-time of the program instead of creating and destroying it each time it comes into and goes out of scope. Therefore, making local variables static allows them to maintain their values between function calls.

The static modifier may also be applied to global variables. When this is done, it causes that variable's scope to be restricted to the file in which it is declared.

Code:

    #include <iostream>
    
    // Function declaration
    void func(void);
    
    static int count = 10; /* Global variable */
    
    main()
    {
        while(count--)
        {
        func();
        }
        return 0;
    }
    // Function definition
    void func( void )
    {
        static int i = 5; // local static variable
        i++;
        std::cout << "i is " << i ;
        std::cout << " and count is " << count << std::endl;
    }

Output:

    i is 6 and count is 9
    i is 7 and count is 8
    i is 8 and count is 7
    i is 9 and count is 6
    i is 10 and count is 5
    i is 11 and count is 4
    i is 12 and count is 3
    i is 13 and count is 2
    i is 14 and count is 1
    i is 15 and count is 0

### `extern`
The extern storage class is used to give a reference of a global variable that is visible to ALL the program files. When you use 'extern' the variable cannot be initialized as all it does is point the variable name at a storage location that has been previously defined.

When you have multiple files and you define a global variable or function, which will be used in other files also, then extern will be used in another file to give reference of defined variable or function.

The extern modifier is most commonly used when there are two or more files sharing the same global variables or functions.

File1: main.cpp

    #include <iostream>
    
    int count ;
    extern void write_extern();
    
    main()
    {
    count = 5;
    write_extern();
    }

File2: support.cpp

    #include <iostream>
    
    extern int count;
    
    void write_extern(void)
    {
    std::cout << "Count is " << count << std::endl;
    }

[Go to Top](https://github.com/CourseReps/ECEN489-Fall2015/wiki/Cplusplus#c)
***

## Standard Data Types
The following list shows the variable type, how much memory it takes to store the value in memory, and what is maximum and minimum value which can be stored in such type of variables.

    Type                    Bit Width           Typical Range
    char                    1byte               -127 to 127 or 0 to 255
    unsigned char           1byte               0 to 255
    signed char             1byte               -127 to 127
    int                     4bytes              2147483648 to 2147483647
    unsigned int            4bytes              0 to 4294967295
    signed int              4bytes              -2147483648 to 2147483647
    short int               2bytes              -32768 to 32767
    unsigned short int      2bytes              0 to 65,535
    signed short int        2bytes              -32768 to 32767
    long int                4bytes              2,147,483,647 to 2,147,483,647
    signed long int         4bytes              same as long int
    unsigned long int       4bytes              0 to 4,294,967,295
    float                   4bytes              +/- 3.4e +/- 38 (~7 digits)
    double                  8bytes              +/- 1.7e +/- 308 (~15 digits)
    long double             8bytes              +/- 1.7e +/- 308 (~15 digits)

[Go to Top](https://github.com/CourseReps/ECEN489-Fall2015/wiki/Cplusplus#c)
***

## Operators

[Go to Top](https://github.com/CourseReps/ECEN489-Fall2015/wiki/Cplusplus#c)
***

## Conditional Statements

[Go to Top](https://github.com/CourseReps/ECEN489-Fall2015/wiki/Cplusplus#c)
***

## Type Casting

[Go to Top](https://github.com/CourseReps/ECEN489-Fall2015/wiki/Cplusplus#c)
***

## Arrays

[Go to Top](https://github.com/CourseReps/ECEN489-Fall2015/wiki/Cplusplus#c)
***

## Pointers

[Go to Top](https://github.com/CourseReps/ECEN489-Fall2015/wiki/Cplusplus#c)
***

## Functions

[Go to Top](https://github.com/CourseReps/ECEN489-Fall2015/wiki/Cplusplus#c)
***

## Preprocessor Macros

[Go to Top](https://github.com/CourseReps/ECEN489-Fall2015/wiki/Cplusplus#c)
***

## Main Function

[Go to Top](https://github.com/CourseReps/ECEN489-Fall2015/wiki/Cplusplus#c)
***

## User-defined Data Types

[Go to Top](https://github.com/CourseReps/ECEN489-Fall2015/wiki/Cplusplus#c)
***

## Inheritance

[Go to Top](https://github.com/CourseReps/ECEN489-Fall2015/wiki/Cplusplus#c)
***

## Dynamic Memory Allocation

[Go to Top](https://github.com/CourseReps/ECEN489-Fall2015/wiki/Cplusplus#c)
***

## Exception Handling

[Go to Top](https://github.com/CourseReps/ECEN489-Fall2015/wiki/Cplusplus#c)
***

## Templates

[Go to Top](https://github.com/CourseReps/ECEN489-Fall2015/wiki/Cplusplus#c)
***

