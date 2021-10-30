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

* JavaScript is unique in that there are multiple ways to declare objects.
* The first method is called an object literal. It can be used to immediately create an object without creating a new class.
    * Example:
    ```
    var student = {
        name:   'John'
        age:    '20'
        school: 'UNB'
    ```
* Another way to create objects, which is similar to Java, is to create a class for the object.
* JavaScript has constructor methods inside of classes like Java, except JavaScript requires the method to be named "constructor".
* Example:
```
class Person {
    constructor(name, age, school){
         this.name = name;
         this.age = age;
         this.school = school;
    }
    
    getAge(){
         return this.age;
    }
}
```
* Then, to create the object you can use the "new" keyword:
```
var p1 = new Person("John", 20, "UNB");
```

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
* Functions declared within an object do not need the function keyword. Instead they can just use the method name, like seen above in the class example.

**Comments**

* Comments in JavaScript are the same as in Java:
```
// this is a single line comment

/**
This is a
multi-line comment
*/
```










