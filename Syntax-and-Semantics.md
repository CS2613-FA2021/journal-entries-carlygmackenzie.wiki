**Variables**

* Since JavaScript is a dynamic language, variable types are not declared in the program like in other languages such as Java and C.
* Instead, there are different key words for declaring variables depending on the scope of the variable.
    * The "let" keyword is block scoped. This means that if a variable is declared within a block, it cannot be accessed outside of that block. A block is a set of opening and closing curly braces ({}).
        * In code:

          ```
          let x = 3;
          ```
    * The "var" keyword is function scoped. This means that the variable can only be accessed inside the function that it is declared in. 
        * In code: 

          ```
          var x = 3;
          ```
    * The "const" keyword is similar to let in that it is also block scoped. The difference is that a const variable cannot be updated or re-declared, so it must be initialized at the time of declaration.
         * In code:

           ```
           const x = 3;
           ```

**Objects**

**Printing**

* To print to the terminal in JavaScript you have to use console.log(). This function automatically skips to a new line each time it is called, but if you want to print multiple values on one line, you can do it by separating the values with commas.
    * Example:
           
           let x = 3;
           let y = "three";
           console.log(x, y);
           
           
**Functions**

* Functions in JavaScript are very similar to functions in Java. The main difference, like with variables, is that JavaScript does not require a return type or data types for the parameters. 
* Functions can be declared with the "function" keyword like so:

```
function myFunction(p1, p2) {
    let sum = p1 + p2;
    return sum;
    // This function returns the sum of p1 and p2
}
```
* Functions declared within an object do not need the function keyword.










