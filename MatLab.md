# Syntax and Semantics

## Variables

* All variables in MatLab are stored as matrices. If a variable is only one value, it is stored in a 1x1 matrix.
* Variable declaration is done the same way as in many other languages, using the assignment operator `=`.
* Data types are not included in the declaration, because the variable is automatically a matrix, and then the compiler decides at runtime what type of values the matrix holds.
* examples:
```
x = 5;
y = 'c';
z = "school";
w = 3.25;
```
## Operators ([source](https://www.mathworks.com/help/matlab/matlab_prog/matlab-operators-and-special-characters.html))

### Arithmetic Operators

* `+` addition
* `-` subtraction
* `.*` element-wise multiplication
* `*` matrix multiplication
* `./` element-wise right division
* `\` matrix left division
* `.^` element-wise power
* `^` matrix power
* `.'` transpose
* `'` complex conjugate transpose
    
### Relational Operators

* `==` equal to
* `~=` not equal to
* `>` greater than
* `<=` less then or equal to

### Logical Operators

* `&` logical AND
* `|` logical OR
* `~` logical NOT

## Printing

* The function for printing in MatLab is disp(). 
* examples
```
x = 5;
y = 'hello';
disp(x);
disp(y);

% output:
5
'hello'
```

## Semicolons

* In MatLab, you have the option to end statements with a semicolon.
* The compiler will not give you an error for not ending a statement with a semicolon like in Java, but if there is no semicolon then that statement will be executed in the command window, so it is usually beneficial to include semicolons to avoid a lot of statements in the command window when you are running your program.
* The exception, of course, would be if you wanted something to show up in the command window. For example, if you want to print the value of the variable, you can actually just type the variable without a semicolon instead of using the disp() function.

* example
```
x = 4;
y = 4

% output
y =
     4
```

## Functions ([source](https://www.mathworks.com/help/matlab/ref/function.html))

* MatLab has various useful built in functions such as a sum function, 
* There is also the option to create your own functions, with the syntax `function [y1,...,yN] = myfun(x1,...,xM)`
* This declares a function named myfun that accepts inputs x1,...,xM, and returns outputs y1,...yN.
* note - function declarations also end with the `end` keyword.
* After a function is declared, it can be called using the function name and passing in the parameters, the same as in most other languages.
* example:
```
function ans = square(x)
    ans = x*x;
end

% separate script %

x = 5;
y = square(5);
disp(y);

% output: 25

```
* MatLab is different than other languages in that functions have to be declared in a separate script, so you cannot declare a function and then use it within the same program.
* The function must be declared inside a script that has the same name as the function. So, in the above example, the square function would be declared in a script titled 'square.m', and then the function could be called from a different script.

## Conditionals ([source](https://www.mathworks.com/help/matlab/matlab_prog/conditional-statements.html))

* Conditional statements in MatLab are very similar to other languages, the main exception being that MatLab requires the `end` keyword to end each statement.
* One minor but important detail is that in MatLab, and else if statement is written as one word, `elseif` not `else if`.

* example
```
a = 45;

if a < 30;
   disp('small');
elseif a < 80
   disp('medium');
else
   disp('large');
end

% output: 'medium'
```

## Comments

* Single line comments in MatLab are done using the percent (%) character.
* Block comments can be done with %{ and %}
```
% this is a single line comment

%{
this is
a 
block comment
%}
```

## Loops

### For Loops ([source](https://www.mathworks.com/help/matlab/ref/for.html))

* The syntax for for loops in matlab is:
    for _index = values_
         _statements_
    end
* note that MatLab relies on the `end` keyword to end all loops and conditional statements. This is different than other languages like Java that use things like curly braces ({}), or Python, which relies solely on indentation.

* example:
```
for i = 1:5
   disp(i);
end

%output:
1
2
3
4
5
```
### While Loops ([source](https://www.mathworks.com/help/matlab/ref/while.html))

* The syntax for while loops in MatLab is similar to that of for loops:
    while _expression_
        _statements_
    end

* example:
```
i = 0;
sum = 0;
while i <= 10;
    sum = sum + i;
    i = i + 1;
end
disp(sum);

% output: 55
``` 

# Data Structures and Libraries

## Matrices and Arrays ([source](https://www.mathworks.com/help/matlab/learn_matlab/matrices-and-arrays.html))

* Matrices are the core of MatLab. Every variable in a MatLab program is stored as a matrix.
* Array creation in MatLab can be done using square brackets:
    * `x = [1 2 3 4];`
    * x now represents a 1x4 array
    * You can also use commas to separate the values in an array instead of spaces:
    * `y = [5,6,7,8];`
    * Either method is completely acceptable.
* Array indexing can be done using parenthesis. It is important to note that unlike most other languages, indexing for arrays and matrices in MatLab begins at 1, not 0.
    * ```
      x = [12 18 22 40];
      y = x(2);
      disp(y);
      % output: 18
      ```

* A matrix is simply a two dimensional array. 
* In other languages such as Java, two dimensional array creation requires the use of nested loops. MatLab, however, is designed to make matrix creation very simple.
* A matrix in MatLab is created the same way as an array, but uses semicolons to separate the rows of the matrix.
    * ` x = [1 2 3; 4 5 6; 7 8 9];`
    * x now represents a 3x3 matrix.
    * If you were to print x, this would be the output:
    * ```
      disp(x);
      % output
      
      1    2    3
      4    5    6
      7    8    9
      ```
* Indexing a matrix is similar to indexing an array, except now there needs to be 2 values inside the parenthesis since we are dealing with rows and columns.
    * ```
      x = [2 4 6 8; 1 3 5 7];
      y = x(1,3);
      disp(y);
   
      % output: 6
      ```

* When you are creating a matrix, you have to make sure each row of the matrix is the same length.
    * For example, if you were to execute the following code:
    * ` x = [1 2 3; 4 5 6; 7 8]; `
    * You will get an error saying that the dimensions of the array are not consistent. 
    * This is because you are trying to create an array with 3 rows of length 3, 3, and 2. 
    
## Numbers

* Numbers in MatLab are represented the same as in most languages. 
* MatLab supports various numeric types including: ([source](https://www.mathworks.com/help/matlab/matlab_prog/specify-hexadecimal-and-binary-numbers.html))
    * Integers `ex. 5, 12, 137`
    * Floating-point numbers `ex. 20.877, 3.54`
    * Complex Numbers `ex. 2 + 3i`
    * Infinity - represented in MatLab by `inf`
    * Not a number/does not exist - represented in MatLab by `NaN`
    * Hexadecimal - `ex. 0x2A = 42`
    * Binary - `ex. 0b101010 = 42`
* Remember in MatLab, all variables are stored as a matrix. So, if a variable is assigned one numeric value, it actually represents a 1x1 matrix of whatever type the numeric value is. 
    * For example, if the following code is executed in MatLab: `x = 5` the result is not that x is equal to 5, but that x is equal to a 1x1 matrix which holds the value 5.

## Booleans

* True value in MatLab represented as `true`, and it is stored as a 1x1 logical array holding the logical value 1.
* False value in MatLab represented as `false`, and it is stored as a 1x1 logical array holding the logical value 0.

## Characters and Strings ([source](https://www.mathworks.com/help/matlab/characters-and-strings.html))

* MatLab supports the use of both characters and strings.
* Characters in MatLab can be declared using single quotation marks:
    * `ch = 'A';`
    * Keeping in mind how MatLab operates, we know that ch now represents a 1x1 matrix of type char, holding the value 'A'.

* Strings in MatLab can be declared using double quotation marks:
    * `str = "Apple";`
    * Once again, the value of str is not actually a string, but a 1x1 matrix of type string holding the value "Apple".

* In MatLab you can also declare character and string arrays. These are done the same way as integer arrays:
    * ```
      fruit = ["Apple" "Banana" "Pear" "Orange"];

      % indexing is also done the same way

      disp(fruit(2));

      % output: Banana
      ```

* Character arrays can also be done in this way:
    * ```
      hello = ['h' 'e' 'l' 'l' 'o'];
      disp(hello(5));

      % output: 'o'
      ```
* However, a different and even simpler ways to declare character arrays is to write out all the characters inside single quotes:
   * ```
     hello = 'hello';
     % this stores the exact same array as the previous example
     disp(hello(5));
     
     % output: 'o'

* This is a unique feature about MatLab. Whereas in other languages you would get an error for trying to declare a char variable with more than one character, MatLab instead turns it into an array of characters.

# Supported Paradigms

## Object-Oriented Programming ([source](https://www.mathworks.com/products/matlab/object-oriented-programming.html))

* Object-oriented programming allows you to define objects that combine data together with method to operate on the data. 
* In MatLab, you can create objects that model behaviour of real world objects.
* Objects in MatLab can be created using the `classdef` keyword.
* See [here](https://www.mathworks.com/products/matlab/object-oriented-programming.html) for more information on how to do use object-oriented programming in MatLab.

## Functional Programming

* MatLab also supports the use of functional programming, which is a method that is about building functions for immutable variables, the opposite of object-oriented programming, in which the functions are mostly fixed but it is the variables that are changing. ([source](https://towardsdatascience.com/why-developers-are-falling-in-love-with-functional-programming-13514df4048e))
* Functional programming is really beneficial for things like data analysis and machine learning. ([source](https://towardsdatascience.com/why-developers-are-falling-in-love-with-functional-programming-13514df4048e))
* Functional programming can be done in MatLab using anonymous functions, which are also used a lot in Racket. ([source](https://www.mathworks.com/matlabcentral/mlc-downloads/downloads/submissions/39735/versions/4/previews/html/functional_programming_examples.html))

## Procedural Programming

* Procedural programming is a paradigm with the fundamental idea of it being that the program is a sequence of instructions to be executed. ([source](https://deepsource.io/glossary/procedural-programming/))

## Imperative Programming

* Imperative Programming is the oldest programming paradigm. ([source](https://www.ionos.ca/digitalguide/websites/web-development/imperative-programming/)) 
* This paradigm is similar to procedural programming, in that there is a clear sequence of instructions. ([source](https://www.ionos.ca/digitalguide/websites/web-development/imperative-programming/))
* In fact, procedural programming is actually considered to be a branch of imperative programming. ([source](https://www.ionos.ca/digitalguide/websites/web-development/imperative-programming/))

# Under the Hood

## Language Type

* MatLab is a scripting language, meaning it does not require an explicit compilation step. ([source](https://spie.org/samples/TT111.pdf))
* Instead, it has a built in compiler called the MatLab compiler, which does the compilation process for the user, allowing them to run their code as soon as they finish writing it. ([source](https://www.mathworks.com/help/compiler/))
* This is a very beneficial aspect of scripting language, but one downfall, however, is that scripting languages tend to be slower than compiled languages such as C and Java. ([source](https://medium.com/jay-tillu/difference-between-scripting-language-and-programming-language-4d520ebf36ef))

## MatLab Environment

* One attribute of MatLab that makes it unique from the other languages we have learned is its environment.
* The MatLab environment features a helpful GUI that allows the user to keep track of different things.
* Elements of MatLab environment include: ([source](https://www.cs.uic.edu/~jbell/CourseNotes/Matlab/Environment.html))
    * The Editor window, which is where the user can create and edit MatLab programs. The user can run these programs simply by clicking the run button.
    * The Command window, where the output of any program run from the Editor window will appear. It also gives the user the option to write code that they want to be executed immediately.
    * The Workspace window, which displays any variables declared in the program as well as their current values. This is particularly helpful for debugging.
    * The Address Bar, which tells the user the current working path.
    * The File Browser, which displays all of the files in your current working directory.

## Memory

* The name MatLab comes from "Matrix Laboratory". 
* This is because in MatLab, every variable is a multidimensional array, no matter what type of data it is. ([source](https://www.mathworks.com/help/matlab/learn_matlab/matrices-and-arrays.html#:~:text=All%20MATLAB%20variables%20are%20multidimensional,often%20used%20for%20linear%20algebra.))
* When a value is assigned to a variable, it is automatically made into an array, and then MatLab allocates a block of memory and stores the array data in that block. It also stores information about the array, like its class and dimensions, in a separate memory block called a header. ([source](https://www.mathworks.com/help/matlab/matlab_prog/memory-allocation.html))
* If new elements are added to an array, MatLab expands the array in memory while still keeping the data adjacent to each other. ([source](https://www.mathworks.com/help/matlab/matlab_prog/memory-allocation.html))
    * This is usually done by finding a new memory block that is large enough to hold the altered array, and then the array gets copied from its previous location in memory to the new memory block.
    * After this, MatLab frees the memory from the previous array location. 

## MatLab and Other Languages

* MatLab is good at interfacing with other languages.
* It can be integrated with components from other programming languages such as Python packages, Java classes, and C and C++ shared libraries. ([source](https://www.mathworks.com/products/matlab/matlab-and-other-programming-languages.html))
* MatLab also has the ability to generate VHDL and Verilog code. ([source](https://www.mathworks.com/help/hdlcoder/#:~:text=HDL%20Coder%E2%84%A2%20generates%20portable,models%2C%20and%20Stateflow%C2%AE%20charts.)) 
* MatLab is compatible with different operating systems including Windows, Mac, and Linux. ([source](https://www.mathworks.com/support/requirements/matlab-system-requirements.html))
* It is compatible with most hardware, however, certain features of the hardware, such as the CPU, memory, hard disk, and GPU will have an impact on the performance of MatLab on your computer. ([source](https://www.mathworks.com/support/requirements/matlab-system-requirements.html))

# Sources

https://spie.org/samples/TT111.pdf 
https://www.mathworks.com/help/compiler/
https://medium.com/jay-tillu/difference-between-scripting-language-and-programming-language-4d520ebf36ef
https://www.cs.uic.edu/~jbell/CourseNotes/Matlab/Environment.html
https://www.mathworks.com/help/matlab/learn_matlab/matrices-and-arrays.html#:~:text=All%20MATLAB%20variables%20are%20multidimensional,often%20used%20for%20linear%20algebra.
https://www.mathworks.com/help/matlab/matlab_prog/memory-allocation.html
https://www.mathworks.com/products/matlab/matlab-and-other-programming-languages.html
https://www.mathworks.com/help/hdlcoder/#:~:text=HDL%20Coder%E2%84%A2%20generates%20portable,models%2C%20and%20Stateflow%C2%AE%20charts.
https://www.mathworks.com/support/requirements/matlab-system-requirements.html
https://www.mathworks.com/help/matlab/matlab_prog/specify-hexadecimal-and-binary-numbers.html
https://www.mathworks.com/help/matlab/learn_matlab/matrices-and-arrays.html
https://www.mathworks.com/help/matlab/characters-and-strings.html
https://www.mathworks.com/help/matlab/ref/for.html
https://www.mathworks.com/help/matlab/ref/while.html
https://www.mathworks.com/help/matlab/ref/function.html
https://www.mathworks.com/help/matlab/matlab_prog/conditional-statements.html
https://www.mathworks.com/products/matlab/object-oriented-programming.html
https://towardsdatascience.com/why-developers-are-falling-in-love-with-functional-programming-13514df4048e
https://www.mathworks.com/matlabcentral/mlc-downloads/downloads/submissions/39735/versions/4/previews/html/functional_programming_examples.html
https://deepsource.io/glossary/procedural-programming/
https://www.ionos.ca/digitalguide/websites/web-development/imperative-programming/
https://www.mathworks.com/help/matlab/matlab_prog/matlab-operators-and-special-characters.html