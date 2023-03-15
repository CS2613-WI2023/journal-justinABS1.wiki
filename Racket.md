# Syntax and Semantics
 ## Defining variables
 In racket we can define variables as follows:
 ```
(define a 10) 
(define greetings "Hello!")
 ```
 As we can see, we don't need to specify data types to variables when declaring them.
 ## Defining functions
 We can define a function in racket as follows:
 ```
 (define (function-name parameter1 parameter2)
 function block)
 ```
 ## Commenting
 In racket we use ; to create single-line comments and we use #|/|# for multi-line commenting
 ```
 ; this is a single-line comment
 ```
 ```
 #|
This is a
multi-line comment
|#
```
 ## Looping/Iteration
 Looping in racket is mainly done in the form of recursion, below is a basic example of how looping through a list would be done in racket using recursion
 ```
#lang racket
(define (loop-list lst)
  (cond
    ((null? lst) '()) ; base case: empty list
    (else
      (display (car lst)) ; print the first element
      (loop-list (cdr lst))))) ; recurse on the rest of the list
 ```
 ## Lambda expressions
 In racket, a lambda expression is a way to define an anonymous function, an anonymous function is a function without a name. The syntax to create a lambda function is as follows:
 ```
(lambda (parameter1 parameter2 ...) body)
 ```
 And here is a basic example of a lambda function that will sum two given arguments:
 ```
(define add (lambda (x y) (+ x y)))
```
 ## Arithmetic
In racket we do math slightly differently compared to how it is done in other programming languages essentially, we call the math operators as functions and our parameters would be what we are computing on
```
(+ 2 2); 2+2 = 4
(/ 2 2); 2/2 = 1
(- 2 2); 2-2 = 0 
(* 2 2); 2*2 = 4
```
# Data Structures
Racket being a high-level programming language has several built-in data structures we can utilize. I am not very familiar with using most of these data structures in racket as the assignments have not required their use. I will mainly talk about the use of lists.
## Lists
Lists are one of the fundamental data structures in Racket, and are used to represent sequences of data. A list is a collection of elements, which can be of any type, separated by white space and enclosed in parentheses. Lists can be easily manipulated using various built-in functions such as car, cdr, cons, append, reverse, etc.
Below are functions that can be used on lists:
```
> (length (list "hop" "skip" "jump"))        ; count the elements

3
> (list-ref (list "hop" "skip" "jump") 0)    ; extract by position

"hop"
> (list-ref (list "hop" "skip" "jump") 1)

"skip"
> (append (list "hop" "skip") (list "jump")) ; combine lists

'("hop" "skip" "jump")
> (reverse (list "hop" "skip" "jump"))       ; reverse order

'("jump" "skip" "hop")
> (member "fall" (list "hop" "skip" "jump")) ; check for an element

#f
```

## Vectors
Vectors are similar to lists, the main differences are that they have a fixed size and their elements can be of any type.
![Example of a vector](https://cs.uwaterloo.ca/~plragde/flaneries/FICS2/vector-racket.png)
## Sets
A set is a collection of unique values, that can be used to remove duplicates.
## Stacks
A stack follows the LIFO approach (Last In First Out). Similar to queues we will be using the push() and pop() methods. The push() method will be used to add elements to the stack and the pop() method will be used to remove elements from the stack 
![Example of a Stack](https://media.geeksforgeeks.org/wp-content/cdn-uploads/20221219100314/stack.drawio2.png)
## Tree
Trees are hierarchical data structures. Meaning that, all the nodes of a tree start from the initial "root" node. This is the very first node that is added to our tree structure. As we add nodes to our tree structure, the tree will grow downwards. Each node in the tree can hold a value(s).
![Tree example](https://media.geeksforgeeks.org/wp-content/uploads/20221124153129/Treedatastructure.png)




# Supported Paradigms
Racket is a multi-paradigm programming language, below are listed supported paradigms in racket.

* Functional programming: Racket is a functional programming language, this programming paradigm uses the idea of "pure" functions, these functions do not have any side effects and will always return the same output for the given input. Functions are treated as first-class objects.

* Object-oriented programming (OOP): Racket also has support for OOP. You can create classes, and have inheritance and polymorphism.

* Imperative programming: Racket supports imperative programming with mutable states, loops, and conditional statements.

* Language-Oriented Programming: Racket has a powerful macro system that enables the creation of domain-specific languages and the extension of the language itself.

* Language Oriented Programming (LOP): Racket supports LOP, which means that within the racket environment, we can create a new programming language. These smaller created languages are usually domain-specific for solving specified problems.

# Under the hood
Racket is a dialect of the language lisp which is a descendant of the Scheme.

Racket is implemented in C, and its core interpreter is written in a language named "C to Scheme" otherwise known as CS2. This CS2 code is compiled into C code and linked with C libraries to create a Racket executable.

# Overall Thoughts
I don't think I can say that I enjoyed programming in Racket. I think this is mainly due to the fact that the syntax is different from what I had previously done which made learning racket tough. As well, Racket has little documentation compared to the previous languages we have done in the class so far. I found the racket documentation not super useful so I was mainly on my own when it came to figuring out various things about the language.
# References
https://docs.racket-lang.org/guide/Lists__Iteration__and_Recursion.html

https://en.wikipedia.org/wiki/Imperative_programming

https://en.wikipedia.org/wiki/Language-oriented_programming

https://docs.racket-lang.org/inside/im_memoryalloc.html#:~:text=Garbage%20collection%20can%20occur%20during,Types%20never%20trigger%20a%20collection.
