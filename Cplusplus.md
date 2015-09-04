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
An operator is a symbol that tells the compiler to perform specific mathematical or logical manipulations. C++ is rich in built-in operators and provides the following types of operators:
* Arithmetic Operators
* Relational Operators
* Logical Operators
* Bitwise Operators
* Assignment Operators
* Misc Operators

### Arithmetic Operators

    Operator    Description
    +           Adds two operands
    -           Subtracts second operand from the first
    *           Multiplies both operands
    /           Divides numerator by de-numerator
    %           Modulus Operator and remainder of after an integer division
    ++          Increment operator, increases integer value by one
    --          Decrement operator, decreases integer value by one

### Relational Operators

    Operator    Description
    ==          Checks if the values of two operands are equal or not, if yes then condition becomes true.
    !=          Checks if the values of two operands are equal or not, if values are not equal then condition becomes true.
    >           Checks if the value of left operand is greater than the value of right operand, if yes then condition becomes true.
    <           Checks if the value of left operand is less than the value of right operand, if yes then condition becomes true.
    >=          Checks if the value of left operand is greater than or equal to the value of right operand, if yes then condition becomes true.
    <=          Checks if the value of left operand is less than or equal to the value of right operand, if yes then condition becomes true.

### Logical Operators

    Operator    Description
    &&          Called Logical AND operator. If both the operands are non-zero, then condition becomes true.
    ||          Called Logical OR Operator. If any of the two operands is non-zero, then condition becomes true.
    !           Called Logical NOT Operator. Use to reverses the logical state of its operand. If a condition is true, then Logical NOT operator will make false.

### Bitwise Operators

    Operator    Description
    &           Binary AND Operator copies a bit to the result if it exists in both operands.
    |           Binary OR Operator copies a bit if it exists in either operand.
    ^           Binary XOR Operator copies the bit if it is set in one operand but not both.
    ~           Binary Ones Complement Operator is unary and has the effect of 'flipping' bits.
    <<          Binary Left Shift Operator. The left operands value is moved left by the number of bits specified by the right operand.
    >>          Binary Right Shift Operator. The left operands value is moved right by the number of bits specified by the right operand.

### Assignment Operators

    Operator    Description
    =           Simple assignment operator, Assigns values from right side operands to left side operand.
    +=          Add AND assignment operator, It adds right operand to the left operand and assign the result to left operand.
    -=          Subtract AND assignment operator, It subtracts right operand from the left operand and assign the result to left operand.
    *=          Multiply AND assignment operator, It multiplies right operand with the left operand and assign the result to left operand.
    /=          Divide AND assignment operator, It divides left operand with the right operand and assign the result to left operand.
    %=          Modulus AND assignment operator, It takes modulus using two operands and assign the result to left operand.
    <<=         Left shift AND assignment operator.
    >>=         Right shift AND assignment operator.
    &=          Bitwise AND assignment operator.
    ^=          bitwise exclusive OR and assignment operator.
    |=          bitwise inclusive OR and assignment operator.

#### Misc Operators

    Operator    Description
    sizeof      sizeof operator returns the size of a variable. For example, sizeof(a), where a is integer, will return 4.
    ? X : Y     Conditional operator. If Condition is true ? then it returns value X : otherwise value Y
    ,           Comma operator causes a sequence of operations to be performed. The value of the entire comma expression is the value of the last expression of the comma-separated list.
    . and ->    Member operators are used to reference individual members of classes, structures, and unions.
    Cast        Casting operators convert one data type to another. For example, int(2.2000) would return 2.
    &           Pointer operator & returns the address of an variable. For example &a; will give actual address of the variable.
    *           Pointer operator * is pointer to a variable. For example *var; will pointer to a variable var.

### Operator Precedence

    Category        Operator
    Postfix         () [] -> . ++ - -
    Unary           + - ! ~ ++ - - (type)* & sizeof
    Multiplicative  * / %
    Additive        + -
    Shift           << >>
    Relational      < <= > >=
    Equality        == !=
    Bitwise AND     &
    Bitwise XOR     ^
    Bitwise OR      |
    Logical AND     &&
    Logical OR      ||
    Conditional     ?:
    Assignment      = += -= *= /= %=>>= <<= &= ^= |=
    Comma           ,

[Go to Top](https://github.com/CourseReps/ECEN489-Fall2015/wiki/Cplusplus#c)
***

## Conditional Statements

### if statement
An if statement consists of a boolean expression followed by one or more statements.

    if(boolean_expression)
    {
    // statement(s) will execute if the boolean expression is true
    }

### if...else statement
An if statement can be followed by an optional else statement, which executes when the boolean expression is false.

    if(boolean_expression)
    {
    // statement(s) will execute if the boolean expression is true
    }
    else
    {
    // statement(s) will execute if the boolean expression is false
    }

### if...else if statements
You can use if another an else statement(s).

    if( boolean_expression 1)
    {
        // Executes when the boolean expression 1 is true
    }
    else if(boolean_expression 2)
    {
        // Executes when the boolean expression 2 is true
    }
    else
    {
        // Executes when none of the expressions are true
    }

### switch statement
A switch statement allows a variable to be tested for equality against a list of values.

    switch(expression)
    {
        case constant-expression  :
                statement(s);
                break; //optional
        case constant-expression  :
                statement(s);
                break; //optional
    
        // you can have any number of case statements.
        default : //Optional
                statement(s);
    }

### Nested if statements
You can use one if or else if statement inside another if or else if statement(s).

    if( boolean_expression 1)
    {
        // Executes when the boolean expression 1 is true
        if(boolean_expression 2)
        {
            // Executes when the boolean expression 2 is true
        }
    }

### Nested switch statements
You can use one swicth statement inside another switch statement(s).

    switch(ch1)
    {
    case 'A': 
        cout << "This A is part of outer switch";
        switch(ch2)
        {
            case 'A':
                cout << "This A is part of inner switch";
                break;
            case 'B': // ...
        }
        break;
    case 'B': // ...
    }

### while statement

    while(condition)
    {
        statement(s);
    }

### do...while statement

    do
    {
        statement(s);
    }while( condition );

### for statement

    for ( init; condition; increment )
    {
        statement(s);
    }

### break statement
When the break statement is encountered inside a loop, the loop is immediately terminated and program control resumes at the next statement following the loop. It can be used to terminate a case in the switch statement. If you are using nested loops (i.e., one loop inside another loop), the break statement will stop the execution of the innermost loop and start executing the next line of code after the block.

### continue statement
The continue statement works somewhat like the break statement. Instead of forcing termination, however, continue forces the next iteration of the loop to take place, skipping any code in between.

For the for loop, continue causes the conditional test and increment portions of the loop to execute. For the while and do...while loops, program control passes to the conditional tests.

[Go to Top](https://github.com/CourseReps/ECEN489-Fall2015/wiki/Cplusplus#c)
***

## Type Casting

\<To be updated\>

[Go to Top](https://github.com/CourseReps/ECEN489-Fall2015/wiki/Cplusplus#c)
***

## Arrays
C++ provides a data structure, the array, which stores a fixed-size sequential collection of elements of the same type. An array is used to store a collection of data, but it is often more useful to think of an array as a collection of variables of the same type. Instead of declaring individual variables, such as number0, number1, ..., and number99, you declare one array variable such as numbers and use numbers[0], numbers[1], and ..., numbers[99] to represent individual variables. A specific element in an array is accessed by an index.

All arrays consist of contiguous memory locations. The lowest address corresponds to the first element and the highest address to the last element.

### Declaring Arrays

    type arrayName [ arraySize ];

This is called a single-dimension array. The arraySize must be an integer constant greater than zero and type can be any valid C++ data type.

### Initializing Arrays

    double balance[5] = {1000.0, 2.0, 3.4, 17.0, 50.0};

If you omit the size of the array, an array just big enough to hold the initialization is created. Therefore, if you write:

    double balance[] = {1000.0, 2.0, 3.4, 17.0, 50.0};



[Go to Top](https://github.com/CourseReps/ECEN489-Fall2015/wiki/Cplusplus#c)
***

## Pointers
Every variable is a memory location and every memory location has its address defined which can be accessed using ampersand (&) operator which denotes an address in memory.

Code to print address of a variable

    int  var1;
    char var2[10];
    
    cout << "Address of var1 variable: ";
    cout << &var1 << endl;
    
    cout << "Address of var2 variable: ";
    cout << &var2 << endl;

Output

    Address of var1 variable: 0xbfebd5c0
    Address of var2 variable: 0xbfebd5b6

### What are Pointers
A pointer is a variable whose value is the address of another variable. Like any variable or constant, you must declare a pointer before you can work with it. The general form of a pointer variable declaration is: `type *var-name;`

    int    *ip;    // pointer to an integer
    double *dp;    // pointer to a double
    float  *fp;    // pointer to a float
    char   *ch     // pointer to character

The actual data type of the value of all pointers, whether integer, float, character, or otherwise, is the same, a long hexadecimal number that represents a memory address. The only difference between pointers of different data types is the data type of the variable or constant that the pointer points to.

### Using Pointers
There are few important operations, which we will do with the pointers very frequently.

* we define a pointer variables
* assign the address of a variable to a pointer
* finally access the value at the address available in the pointer variable. This is done by using unary operator * that returns the value of the variable located at the address specified by its operand.

Sample code

    int  var = 20;   // actual variable declaration.
    int  *ip;        // pointer variable 
    
    ip = &var;       // store address of var in pointer variable
    
    cout << "Value of var variable: ";
    cout << var << endl;
    
    // print the address stored in ip pointer variable
    cout << "Address stored in ip variable: ";
    cout << ip << endl;
    
    // access the value at the address available in pointer
    cout << "Value of *ip variable: ";
    cout << *ip << endl;

Output

    Value of var variable: 20
    Address stored in ip variable: 0xbfc601ac
    Value of *ip variable: 20


### Void Pointers
The void pointer is a special type of pointer that can be pointed at objects of any data type! A void pointer is declared like a normal pointer, using the `void` keyword as the pointer’s type: `void *vp;`

void pointer initialization

    int nValue;
    float fValue;
    
    struct Something
    {
        int n;
        float f;
    };
    
    Something sValue;
    
    void *ptr;
    ptr = &nValue; // valid
    ptr = &fValue; // valid
    ptr = &sValue; // valid

However, because the void pointer does not know what type of object it is pointing to, it cannot be dereferenced directly. Rather, the void pointer must first be explicitly cast to another pointer type before it is dereferenced (access a value to which a pointer points).

    int value = 5;
    void *ptr = &value;
    
    // cannot dereference ptr because it is a void pointer
    
    int *intPtr = (int*)ptr; // cast from void* to int*
    
    cout << *intPtr << endl; // can dereference intPtr

In general, it is a good idea to avoid using void pointers unless absolutely necessary, as they effectively allow you to avoid type checking. This allows you to inadvertently do things that make no sense, and the compiler won’t complain about it.

### NULL Pointer
It is always a good practice to assign the pointer NULL to a pointer variable in case you do not have exact address to be assigned. This is done at the time of variable declaration. A pointer that is assigned NULL is called a null pointer. The NULL pointer is a constant with a value of zero defined in several standard libraries, including iostream. `int  *ptr = NULL;`

To check for a null pointer you can use an if statement as follows:

    if(ptr)     // succeeds if p is not null
    if(!ptr)    // succeeds if p is null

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

