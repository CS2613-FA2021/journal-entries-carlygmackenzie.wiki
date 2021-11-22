# Syntax and Semantics
## Variables

* Variables in Racket are declared using the 'define' keyword
* Racket is different from other languages in that all operations are enclosed in parameters, including variable declarations
* As Racket is a scripting language, the variable type is not declared
* The format for declaring variables is like so:
```
(define var1 2)
(define var2 "hello")
```
## Functions

* The `define` keyword is also used to declare functions in Racket. This is slightly different than other programming languages, which use different keywords to distinguish between function and variable declarations.
* The syntax for a function declaration is `(define (func_name arguments) (function operation))`
* here is an example of a simple sum function:
```
(define (sum x y) (+ x y))
```
* To call a function, use parameters with the name of the function followed by the function arguments:
```
(sum 3 4)
; output => 7
```
* For simple functions that take up only one line, such as the one above, lambda functions can be very useful.
* lambda functions are also called anonymous functions, because the functions are not named.
* they are usually used for simple functions that are not going to be used repeatedly in the program, and therefore it is not important to name them
* here is an example of the above sum function written as a lambda function:
```
((lambda (x y) (+ x y)) 3 4)
; output is still 7
```
* note that lambda functions are meant to be defined and executed all at once; you will not be able to call a lambda function later on in the program.

* functions can also be much more complex and span multiple lines. See the assignment for various examples of more complex functions.
* functions can also be nested, which is a very interesting functionality of Racket. For example, see the function `(count-frames xexpr)` in XMLParse.rkt (question 3 of assignment). This function actually contains the helper function inside of it.

## Conditionals

**if Statements**

* The syntax for if statements in Racket is (if test-expr then-expr else-expr).
* One difference with if statements between Racket and some other languages is that an else statement is required
* examples:
```
(if (positive? -5) "error" 2)
; output => 2

(if (positive? 5) 2 "error")
; output => 2
```

**cond**

* If you have multiple cases you want to test, you can use the `cond` operation.
* The syntax for this is (cond cond-clause ...) where cond-clause = [test-expr then-body ...+][else then-body ...+]
* If a cond-clause begins with else, it has to be the last clause
* examples:
```
(cond
  [(positive? -5) "error")]
  [(zero? -5) "error")]
  [(negative? -5) "correct)]

; output => "correct"
```

## Comments

* Single line comments in Racket begin with ;
* Multi-line comments begin with #| and end with |#
* Multi-line comments can also be nested

```
; this is a single line comment

#| this is a multi-line
   comment
   #|
      this is a nested 
      multi-line comment
   |#
|#
```
## Loops

* Racket supports for loops, which can iterate over lists, vectors, strings, sets, etc.
* The syntax for for loops is (for ([id sequence-expr] ...) body ...+)
* Examples:

```
(for ([i '(1 2 3)])
  (display i))

; output => 123

(for ([i 4])
  (display i))

; output => 0123


(for ([i my_list])
  (print(* i 2)))

; output => 2468
```

## Recursion

* Looping can be useful in Racket, but there is much more emphasis to use recursion whenever possible
* This is true with any language that does functional programming, which although is not Racket's only functionality, it happens to be a large part of it, and therefore recursion is extremely prevalent in Racket.
* The reason Recursion is so important in functional programming is because it helps avoid the mutation of values, something that is highly discouraged in functional programming.
* Also, many data structures, such as lists, are defined recursively in Racket, so it just makes sense to work with them using recursion.
* Recursion is used in all 3 of the assignment questions, which further proves this point, as most of the functions I used in the questions I would probably have not implemented using recursion in another language such as Java
* Tail recursion is a distinct form of recursion where the return value of the recursive branch is just the value of the next recursive call.


# Data Structures and Libraries
## Numbers
* Racket supports all different types of numbers:

* Integers are written as expected
  * ex. 12, 35, 9999999
* Binary numbers are written as '#b' followed by the binary number
  * ex. #b111 = 7, b1010 = 10
* Octal numbers are written as '#o' followed by the octal number
  * ex. #o23 = b010011 = 19
* Hexadecimal numbers are written as '#x' followed by the hexadecimal number
  * ex. #x23 = b00100011 = 35
* Real numbers, usually expressed as 'doubles' in other languages, are written as they would normally appear
  * ex. 22.15, 100.4443, 0.6
* Rational numbers are written as numerator/denominator
  * ex. 1/2, 3/4, 87/85

## Operations

* Racket has many predefined operations, which can be called using the form (f x y z ...), where f is the operation, and x, y, z, ..., are the operators.
* This format is different than in many other languages like Python and JavaScript
* For example, to perform an addition operation on two integers, you would normally expect to do something like this:
  * ```
    (8 + 7)
    ```
* In Racket, however, the operation comes first in the function, so it actually looks like this:
  * ```
    (+ 8 7) ;output = 15
    ```
* The following is a list of many other predefined operation functions in Racket and how they are formatted:
  * ```
    (- 12 5) = 7 ;subtracts 7 from 12

    (* 3 3) = 9 ;multiplies 3 and 3

    (expt 5 2) = 25 ;raises 5 to the exponent 2

    (quotient 11 4) = 2 ;divides 11 by 4

    (/ 11 4) = 2 3/4 ;divides 11 by 4

    ;; note difference between quotient and / function: 
    ;; quotient performs integer division, while / leaves the answer in its rational form

    (remainder 11 4) = 3 ;outputs the remainder from dividing 18 by 4
     
    ```

## Booleans

* The value 'true' is represented by `#t`
* The value 'false' is represented by `#f`

## Pairs and Lists

* Pairs and lists are a very crucial part of the Racket language
* A pair contains exactly two values
* There are two procedures that are very useful with pairs in Racket:
  * car - returns the first value of a pair
  * cdr - returns the second value of a pair
  * example:
    ```
    (define my_pair '(2 3))
    (car my_pair) ; returns 2
    (cdr my_pair) ; returns 3
    ```
* A list is recursively defined. A list in Racket is actually just a pair, but the second value is a list.
* The car and cdr procedures also work on lists. Car returns the first value of the list, and cdr returns the rest of the list.
  * example:
    ```
    (define my_list '(2 3 4 5 6 7 8))
    (car my_list) ; returns 2
    (cdr my_list) ; returns '(3 4 5 6 7 8)
    ```
* Lists and pairs in Racket are immutable by default.
   * There is such thing as mutable lists, however, it is strongly discouraged with modern Racket code

* There are several pre-defined functions in Racket that can be used with lists and pairs.
* One that is very useful is the cons function. The syntax is `(cons a d)`, and it returns a newly allocated pair where a is the first element and d is the second element.
* This also works for lists (d can be a list instead of a single value)
* d can also be an empty list, if you wanted to create a new list with only one value
* examples:
```
(cons 2 3)
; output: '(2 . 3)

(cons 4 '())
; output: '(4)

(cons 1 '(2 3 4 5))
; output: '(1 2 3 4 5)

```

# Supported Paradigms

**Functional Programming**

*  Referenced a few times in this journal so far, functional programming is a type of programming that is centered around immutable variables. It is useful for things like data analysis and machine learning.

**Logic Programming**

* Racket also supports a type of programming called logic programming. This is a paradigm in which a program uses a system of formal logic to declare rules of a problem. These rules are written as logical clauses.

**Modular Programming**

* Modular programming involves separating a program into different sub-programs. One benefit of this style of programming is that it easily allows for reuse of code.

# Under the Hood

**Language Type**

* Racket, like Python and JavaScript, is a scripting language, meaning it is executed in a run-time environment by an interpreter. 
* This also means that again, like Python and JavaScript, the variable types and return types are not declared in the code itself. Instead, this is done by the compiler at run-time.

**Lisp Descendent**

* Racket is a descendent of Scheme, which itself is a descendent of a programming language called Lisp. Therefore, Racket and Lisp share the same core ideas.
* One characteristic they share is prefix notation, in which the operations come before the arguments, which is exemplified several times throughout this journal.
* Both languages place a lot of emphasis on functional programming, a type of programming that forces the user to avoid mutation and rely on state.

**Memory**

* Racket uses the malloc function and other allocation functions to manage memory.
* These functions are provided by a garbage collector, which is a type of automatic memory management that looks for memory that was allocated but is no longer being referenced, and then reclaims that memory.
* Whereas is C language the programmer is responsible for allocating and freeing memory, the garbage collector in this case essentially does the work for us.

**Compilation and Dr Racket**

* Racket comes with its own integrated development environment, called Dr Racket. It allows users to write, compile, and run their code all in one application.
* Racket code gets compiled in two stages:
   * First, the Racket BC runtime system, which is implemented in C language, compiles the code from the source into bytecode format
   * Next, the JIT (Just-in-time) compiler converts the bytecode into machine code, I/O, functionality, threads, and memory management.
   * The JIT compiler, like with Python and JavaScript, only compiles the code at runtime.

**References**
https://learnxinyminutes.com/docs/racket/
https://www.tutorialspoint.com/lisp/index.htm
https://docs.racket-lang.org/reference/pairs.html
https://beautifulracket.com/explainer/functions.html
https://docs.racket-lang.org/reference/if.html
https://docs.racket-lang.org/guide/for.html
https://docs.racket-lang.org/inside/im_memoryalloc.html
https://racket-lang.org/
https://docs.racket-lang.org/inside/overview.html
https://towardsdatascience.com/why-developers-are-falling-in-love-with-functional-programming-13514df4048e
https://www.computerhope.com/jargon/l/logic-programming.htm
https://www.geeksforgeeks.org/modular-approach-in-programming/
