**Functional Programming**
```
Functional programming is sometimes defined in opposition to object-oriented programming (OOP) and procedural programming. That is misleading as these approaches are not mutually exclusive and most systems tend to use all three.
 
The ideal in functional programming is what is known as pure functions. A pure function is one whose results are dependent only upon the input parameters, and whose operation initiates no side effect, that is, makes no external impact besides the return value.

1. First Class Functions
   Beyond the pure function ideal, in actual coding practice functional programming hinges on first-class functions. A first-class function is a function that is treated as a “thing in itself,” capable of standing alone and being treated independently.

2. Higher Order Functions
   A function that accepts a function as an argument, or returns a function, is known as a higher-order function — a function that operates 
   upon a function.
   Both JavaScript and Java have added improved function syntax in recent years. Java added the arrow operator and the double colon operator.
   JavaScript added the arrow operator.
```
**Advantages of Functional Programming**
```
1. Easy Debugging
   Debugging and writing code with fewer bugs becomes quite a bit easier with pure functions. Because each function is simply a mapping of 
   inputs to outputs, a simple stack trace or print statement at each level will reveal problems. With imperative paradigms, you could have 
   a shared or mutable state almost anywhere else in the code base that’s potentially causing the bug.

2. Thread Safe
   Pure functions are by definition thread-safe. Code is thread-safe when we can guarantee that no two concurrent processes will be trying 
   to access the same data at the same time. This is called a race condition and is one of the hardest kinds of bugs to pin down. Because 
   pure functions never share state with other sections of a program they can’t have a race condition. 
```


**Imperative Programming**
```
Imperative programming is a software development paradigm where functions are implicitly coded in every step required to solve a problem. In imperative programming, every operation is coded and the code itself specifies how the problem is to be solved, which means that pre-coded models are not called on.

Example:- 
       A simplified example to distinguish between an imperative and declarative approach is to think of giving driving directions. An 
       imperative approach would provide step-by-step instructions on how to arrive at a given destination. A declarative approach would 
       provide the address of the destination, without concern about how it’s found.
 
       The models from which declarative programming gets its functions are created through imperative programming. As better methods for 
       functions are found through imperative programming, they can be packaged into models to be called upon by declarative programming.
```

**Declarative Programming**
```
In a nutshell, declarative programming consists of instructing a program on what needs to be done, instead of telling it how to do it. This approach involves providing a domain-specific language (DSL) for expressing what the user wants. This DSL shields user from messy low-level constructs while still achieving the desired end-state.
```