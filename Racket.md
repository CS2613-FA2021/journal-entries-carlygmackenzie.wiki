# Syntax and Semantics
## Variables

* Variables in Racket are declared using the 'define' keyword


# Data Structures and Libraries
## Numbers
* Racket supports all different types of numbers:

* Integers are written as expected
  * ex. 12, 35, 9999999
* Binary numbers are written as 'b' followed by the binary number
  * ex. b111 = 7, b1010 = 10
* Octal numbers are written as 'o' followed by the octal number
  * ex. o23 = b010011 = 19
* Hexadecimal numbers are written as 'x' followed by the hexadecimal number
  * ex. x23 = b00100011 = 35
* Real numbers, usually expressed as 'doubles' in other languages, are written as they would normally appear
  * ex. 22.15, 100.4443, 0.6
* Rational numbers are written as numerator/denominator
  * ex. 1/2, 3/4, 87/85
* Finally, complex numbers are written in their usual form
  * ex. 2 + 3i

**go over this section**

## Functions

* Racket has many predefined functions, which can be called using the form (f x y z ...), where f is the operation, and x, y, z, ..., are the operators.
* This format is different than in many other languages like Python and JavaScript
* For example, to perform an addition operation on two integers, you would normally expect to do something like this:
  * ```
    (8 + 7)
    ```
* In Racket, however, the operation comes first in the function, so it actually looks like this:
  * ```
    (+ 8 7) ;output = 15
    ```
* The following is a list of many other predefined functions in Racket and how they are formatted:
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

* A pair contains exactly two values
* There are two procedures that are very useful with pairs in Racket:
  * car - returns the first value of a pair
  * cdr - returns the second value of a pair
  * example:
    ```
    
    ```
  

# Supported Paradigms

# Under the Hood

**References**
https://learnxinyminutes.com/docs/racket/