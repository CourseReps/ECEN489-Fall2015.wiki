# LLVM (Low Level Virtual Machine)
### What is LLVM?
The LLVM project is a collection of compiler tools and technology. It is an open-source project with many contributors and collaborators. It is written in C/C++ and provides tools and components for optimization as well as other stages of compilation. The LLVM project was started in 2000 at the  University of Illinois at Urbana–Champaign, under the direction of Vikram Adve and Chris Lattner.


### Compilers
A compiler is a program that take source code as an input and outputs compiled code. This compiled code could be a binary executable, or an intermediate low-level language. In essense, it is a translator that translates human-readable source code into something more understandable to the computer. 


![](http://www.labouseur.com/courses/compilers/compilers/alan/images/CompilerPhases.png)


### Issues with compilers (reasons for LLVM)
There are many issues with (non-LLVM) compilers that the LLVM project attempts to solve:
* Compilers are relatively difficult to develop. Certain parts of compilers do not have much reusable code. The LLVM provides components for developing compilers to facilitate the creation of new compilers.

* Many compilers are old and built on old technology (GCC was originally released in 1987!). LLVM uses the latest technology and literature to build compilers with modern features, and that compile fast code quickly.

* Most compilers are platform dependent. This is understandable because they are inherently producing platform dependent output, so there are parts of the compiler that cannot be cross platform. However, LLVM allows for as much of the compiler to be cross-platform as possible.

* Compilers do not share code. This creates a lot of duplicate work. LLVM provides components that can be re-used, and compilers that use them can share the benefits when these components are improved or updated.

### What is LLVM? (revisited)
* Primary Mission: build a set of modular compiler components
     * Reduces the time & cost to construct a particular compiler
     * Components are shared across different compilers
     * Allows choice of the right component for the job

* Secondary mission: Build compilers out of these components, specifically very fast and optimized compilers