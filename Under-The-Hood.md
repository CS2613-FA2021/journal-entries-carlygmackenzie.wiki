**Language Type**

* JavaScript, similar to Python, is a dynamic scripting language
A scripting language is one in which the program is translated into machine-level code and executed in a run-time environment by what is called an interpreter, instead of a compiler.
     * lower level languages such as Java and C need to be manually compiled, whereas JavaScript does not
* A dynamic language is one in which operations are done during run-time, such as declaring data-types of variables.
* This effects the programmer in different ways. It gives the programmer more flexibility in writing the code. For example, there is no need to declare data types or return types before hand, since this is done during run-time. This makes the language easier to learn, as there are not as many "rules" when it comes to writing the code. It also makes it easier to alter as changes are needed

**JavaScript Engine**

* The JavaScript engine converts the code in a JavaScript program to machine-readable language. It is the reason we do not have to manually compile our JavaScript programs 
* One of the most popular JavaScript Engines is V8, which is written in C++
* Inside the JS Engine, the code goes through the Parser, AST, Interpreter, Profiler, then Compiler.
* The Parser categorizes code based on JavaScript Keywords (ex. separates functions, variables, etc)
* The AST, or Abstract Syntax Trees uses the allocation from the Parser to create a tree
* The interpreter changes the code into byte code. This byte code will be used temporarily until the compiler produces the optimized code
* The profiler passes the input to the compiler after looking for code optimizations
* Finally, the compiler produces the optimized code, which will replace the temporary byte code.

**Interfacing and Applications**

* JavaScript used to only run in browsers, but is becoming more versatile.
* For example, it is becoming increasingly more common to use on server side applications with Node.js for example.
* Node.js is built with the V8 JavaScript Engine and is an open source server environment that handles event-driven I/O
* Node.js uses asynchronous programming, which makes it an efficient way to handle requests
* It can be used to collect data, create dynamic page content, create, open, read, write, delete, and close files on the server, and more.
* Along with this, JavaScript is still widely known for its use in web development. 
* It is used with languages like HTML and CSS. While these give web pages their structure and style, JavaScript is what can make the web pages interactive.
* JavaScript is also able to interact with hardware. This can be done with embedded JavaScript, Node.js, and from within a browser.

**Memory**

* Since JavaScript is a high level language, memory allocation does not have to be done manually by the programmer
* When the code is compiled by the JavaScript Engine, all of the primitive data types are stored in the stack, since the amount of memory needed can be predetermined by the compiler
* For dynamic allocation of memory, such as arrays where the size is not declared in the program, the compiler cannot store it on the stack since it does not know how much memory it will take up before execution.
* Instead, these types of variables are stored in the heap space.
* In lower level languages like C, these memory allocations would have to be done by the programmer, but in JavaScript it is taken care of by the JavaScript Engine.
* JavaScript, as well as other high-level languages, also uses what is called a "garbage collector", which is a software that is in charge of finding memory allocation that is no longer being used and freeing it. 



