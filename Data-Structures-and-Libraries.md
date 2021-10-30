**Numbers** 
* Numbers in JavaScript are written just as a regular number would be (eg. 14, 5, 12, etc)

**Arithmetic Operators**
* Arithmetic operators are the same as one would expect in regular mathematics as well as in other programming languages such as Java 
* The arithmetic operators are +, -, * (multiplication operator), / (division operator), and % (remainder operation)

<!--- Journal Entry Week 2 -->

**Special Numbers**
* There are 3 special numbers in JavaScript:
     * Infinity, representing positive infinity
     * -Infinity, representing negative infinity
     * NaN - not a number. Results when an outcome is undefined, 
       such as dividing by 0

**Strings**
* Strings are written by enclosing characters in either '', "", 
  or ``
* \n and \t can be used to indicate a newline or tab, 
  respectively
* There is only one operator that applies to strings, +, which 
  is used for string concatenation

**Boolean Values**
* The keywords for Boolean values in JavaScript are the same as 
  in many other languages; true and false

**Comparisons**
* Comparative operators can be used for numbers and strings. 
  They are ==, >=, <= and !=.
* The only value not equal to itself is NaN

**Empty Values**
* There are two empty value keywords in JavaScript - null and 
  undefined
* They both mean the same thing, and can be used 
  interchangeably.

**Automatic Type Conversion**
* In JavaScript, if an operator is applied to the "wrong" type 
  of value, JavaScript will essentially fix it for you by 
  converting the value to the type that it is expecting.
* This is called **type coercion**
* e.g. if you have the command 3 * null, JavaScript will convert 
  the null to 0, because it was expecting an integer value not 
  an empty value.
* If it not obvious and JavaScript cannot figure out what to 
  convert the value to, this will result in a NaN.

**Arrays**
* Declaring arrays is very similar to Java, except once again the datatype is not declared:
```
const array = [1,2,3,4,5];
```
* You can add and remove elements using push() and pop() methods
* You can also change values at certain indexes the same way you would in Java:
```
array[3] = 7;
```
      
     