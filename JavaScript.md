What is JavaScript? JavaScript is a lightweight, weakly typed scripting/programming language. JavaScript enables programmers to implement complex functionality to webpages. JavaScript is mostly likely what is being used when a webpage is displaying updates, animated graphics, etc. (I.E most things that are not static on a webpage).

##  Syntax & Semantics
### Declaring Variables
In JavaScript there are multiple ways to declare a variable based on what you need to do with said variable.
* `const a;`
* `var a;`
* `let a;`
* `a;`

**Note:**
We can see in the above example, that we do not need to specify the type of variable. This is because JavaScript is a weakly typed language.

Now as we can see there are multiple ways to declare variables in JavaScript, how can we tell when to use `const/var/let?`

1. const
***

Const is going to be used to declare a variable with a constant value. Variables declared with const **cannot** be updated or re-declared.
```js
const sayHello = "Hello my friend";
sayHello = "Bonjour mon ami"; //error: Assignment to constant variable. 
```
```js
const sayHello = "Hello my friend";
const sayHello = "Bonjour mon ami"; //error: Identifier 'sayHello ' has already been declared
```
2. var
***
Variables that are declared by var are only available throughout the function what they were declared within. 
```js
    var testVariable = "Hello friend";
    
    function testFunction() {
        var greetings = "Hello Sir";
    }
    console.log(greetings); // error: greetings is not defined
```
The variable greetings is declared within the function and can only be called within the function. 
```js
    var testVariable = "Hello friend";
    
    function testFunction() {
        var greetings = "Hello Sir";
        console.log(greetings); // Hello Sir
    }
    testFunction();
    console.log(testVariable); // Hello Friend
```
Variables declared with var can also be re-declared and updated.
```js
    var greeter = "hey hi";
    var greeter = "say Hello instead";
```

3. let
***
Variables declared by let are only available within the block they have been defined within.
The following code examples are taken from [freeCodeCamp](https://www.freecodecamp.org/news/var-let-and-const-whats-the-difference/)

```js
 let greeting = "say Hi";
   let times = 4;

   if (times > 3) {
        let hello = "say Hello instead";
        console.log(hello);// "say Hello instead"
    }
   console.log(hello) // hello is not defined
```
Unlike var, let can be updated but cannot be re-declared
```js
   // This works 
   let greeting = "say Hi";
   greeting = "say Hello instead";
```
```js
   // this will not work
    let greeting = "say Hi";
    let greeting = "say Hello instead"; // error: Identifier 'greeting' has already been declared
```
More Examples on JavaScript syntax can be found [here](https://www.w3schools.com/js/js_syntax.asp).
### Primitive Data Types
JavaScript offers seven primitive data types:
* **string** 

    A string in JS is simply a sequence of characters.
    ```js
    var x = "Hello World";
    var y = 'Hello Friends';
    ```
* **number**

    In JavaScript numbers are represented in the IEEE-754 format
    ```js
    123 // an example of an integer
    123.123// an example of a floating-point number
    0b1110// binary example of 13
    0o377// octal example of 255
    0xFF// hexadecimal example of 255
    ```
* **bigint**

    Used for very large numbers
* **boolean**

    can take the values of either -> true or false
    these values determine which sections of code to execute
    ```js
    var a = true
    if(a == true){
        console.log("a is true");
    }else{
        console.log("a is false");
    }

    ```
* **undefined**

      
    The value 'undefined' is automatically assigned to variables that have just been declared. Undefined is also returned when object properties are accessed and don't exist. 
    ```js
    let variable; // declared but not defined -> will hold value of 'undefined'
    ```
* **symbol**

    The sole purpose of symbols in JavaScript is to act as a unique identifier of object properties. 
    ```js
    const symbol1 = Symbol("Text")
    const symbol2 = Symbol("Text")
    symbol1 === symbol2 // false
* **null**

    A null value is a reference that points to a non-existent/invalid object.
    
    >In JavaScript, null is marked as one of the primitive values, because its behavior is seemingly primitive. However, when using the typeof operator, it returns "object".

### Commenting
Commenting in JavaScript is done by using "//". Any code after the double slashes will not execute. Blocks of code can be commented as /* */ and anything within the block will not be executed
Basic Example:
```js
var x = 6;
// console.log(x) This will not execute
```
Commenting blocks of text
```js
/*
This
is
a
multi-line
comment
*/

```

### Functions
Just like in Java and Python we can create functions in JavaScript. Here is a very basic example of a function:
```js
function sum(num1,num2){
    return num1 + num2;
}
console.log(sum(1,2)) // returns and prints the value 3
```
## Data Structures & Libraries
#### **Arrays**
An array is a data structure that allows a variable to hold more than 1 value, arrays in JavaScript can hold a mixture of different types of variables (integers, strings, etc)

We can access information within the array through its indices. An indice is simply the position of a cell that is found within the array.


![Example of an Array](https://media.geeksforgeeks.org/wp-content/uploads/20220721080308/array.png)
```js
// defining an array
var arr = []; // array is currently empty
var car1 = "Toyota";
var car2 = "Honda";
arr[0] = car1 // setting the first indice of the array to the value of the variable in "car1"

```
We can add elements to array by using the push() method
```js
var arr = ["Toyota","Honda"] // Initializing the array with 2 elements
arr.push("Ford") // Adding "Ford" to the end of the array
var arrayLength = arr.length() // This method returns the amount of elements in the array, in this case it would return 3
```

#### **Dictionary/Map**
A dictionary/map holds a collection of key-value pairs. Each key is unique in a map. Each key "maps" to the value they are associated with. A real life example would be languages and their associated abbreviations where the key in this situation would be the non-abbreviated language and the value would be the abbreviation. Another example could be student names as keys and their student IDs as values. (French -> fr, English -> en, Japanese -> ja)

<a href="https://ibb.co/0ntLfQF"><img src="https://i.ibb.co/zmJgSN7/map.png" alt="map" border="0"></a>

Every Map/Dictionary structure has methods to set/delete keys/values as well as methods to obtain values given keys
```js
const map = new Map() // initialize the map with the name "map"
// first parameter in .set() is the key and the second parameter is the value
map.set(1,0); 
map.set("He","Boy")
map.set("She","Girl")
map.get(1) // returns 0
map.delete("He") // will remove the key "He" along with its associated value
```

#### Queues

A queue follows the idea of FIFO (First In First Out). A queue is a data structure that the programmer will make himself, we cannot call a method `var queue = new Queue()// NOT POSSIBLE` to create a queue for us, we will have to call the push() and shift() methods to simulate a queue
Queues require two methods: 
* Enqueue(), This method will add a variable to the back of the queue. We will be using the push() method to do this
* Dequeue(), This method will remove a variable from the front of the queue. We will be using the shift() method to do this

![Example of queue](https://media.geeksforgeeks.org/wp-content/cdn-uploads/20221213111946/fifo-property-in-Queue.png)

```js
var queue = [];
queue.push(1);         // [1] is the current queue
queue.push(2);         // queue is now [2, 1]
console.log(queue)     // [1,2]
queue.shift();         // [2]
console.log(queue)     // [2]

```
#### **Trees**
***
Trees are hierarchial data structures. Meaning that, all the nodes of a tree start from the initial "root" node. This is the very first node that is added to our tree structure. As we add nodes to our tree structure, the tree will grow downwards. Each node in the tree has the capability to hold a value(s). 

![Tree example](https://media.geeksforgeeks.org/wp-content/uploads/20221124153129/Treedatastructure.png)
    
    
Basic code for a node in a tree:

```js
class TreeNode {
    constructor(val) {
        this.val = val; // value stored in the node
        this.subNodes = []; // array of sub nodes
        this.parent = null; 
    }
}
```
#### Stacks

A stack follows the LIFO approach (Last In First Out). Similar to queues we will be using the push() and pop() methods. The push() method will be used to add elements to the stack and the pop() method will be used to remove elements from the stack
![Example of a Stack](https://media.geeksforgeeks.org/wp-content/cdn-uploads/20221219100314/stack.drawio2.png)
```js
var stack = [];
stack.push(1);       // stack is now [1]
stack.push(2);       // stack is now [1, 2]
console.log(stack);
stack.pop(); // stack is now [2]
console.log(stack);
```

### Libraries

Add more information about specific libraries (their uses, etc) add information about creating functions to syntax and semantics
talk about pros and cons of the language

JavaScript has lots of useful libraries, here is a list of some popular libraries:
* jQuery library.
* React library.
* D3.js library.
* Underscore library.
* Lodash library.
* Algolia Places library.
* Anime.js library.
* Animate On Scroll library.

## Supported Paradigms

### Object-Oriented Programming [1]
JavaScript supports object-oriented programming. This means programs can be written as collections of classes and objects. 
```js
function Dog(name,age) {
    this.name = name;
    this.age = age;
}
let dog1 = new Dog("Henry",1);
console.log(dog1.name); // Henry
console.log(dog1.age); // 1

```
### Functional Programming [2]
> In computer science, functional programming is a programming paradigm where programs are constructed by applying and composing functions. It is a declarative programming paradigm in which function definitions are trees of expressions that map values to other values, rather than a sequence of imperative statements which update the running state of the program. (Wikipedia)


### Asynchronous Programming [3]

> Asynchronous programming is a technique that enables your program to start a potentially long-running task and still be able to be responsive to other events while that task runs, rather than having to wait until that task has finished. Once that task has finished, your program is presented with the result 
Example of Synchronous Programming
```js
const name = 'Justin';
const greeting = ("Hello, my name is"+ name);
console.log("This will be the second statement")
console.log(greeting);
// "Hello, my name is Justin"
// "This will be the second statement"

```
JavaScript will execute the program line-by-line. This means if the program runs into an operation that might take some time, the whole program will be "blocked" until the operation is finished. This is where we would introduce asynchronous programming to fix this problem.

Asynchronous programming will be able to continue running the program while the potentially long operation is running at the same time this means the program will no longer block on the operation that takes time to complete

Example of Asynchronous Programming
```js
setTimeout(() => {
    console.log("Delayed for 1 second.");
  }, "1000")
console.log("Hello my name is Justin");
/*
Output:
Hello my name is Justin
Delayed for 1 second.
*/
```
Normally we would expect for the "Delayed for 1 second." to print first. Because setTimeout() is an asynchronous function, the program is not paused and can continue execution, this is why "Hello my name is Justin" is printed first even though it is the second console.log() statement



### Polymorphism/Inheritance [4]
JavaScript supports both polymorphism and inheritance **but** JavaScript does not support multiple inheritance

Example of Inheritance (Taken from W3Schools)

```js
class Car {
  constructor(brand) {
    this.carname = brand;
  }
  present() {
    return 'I have a ' + this.carname;
  }
}

class Model extends Car {
  constructor(brand, mod) {
    super(brand);
    this.model = mod;
  }
  show() {
    return this.present() + ', it is a ' + this.model;
  }
}

```
Example of JavaScript Polymorphism (Taken from W3Schools)
```js
 class firstClass {
        add() {
            console.log("First Method")
        }
    }
    class secondClass extends firstClass {
        add() {
            console.log(30 + 40);
        }
    }
    class thirdClass extends secondClass {
        add() {
            console.log("Last Method")
        }
    }
```

References: [OOP]( https://www.freecodecamp.org/news/how-javascript-implements-oop/)[1]  , [Functional Programming](https://en.wikipedia.org/wiki/Functional_programming)[2] ,  [Asynchronous Programming](https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Asynchronous/Introducing)[3], [Inheritance](https://www.w3schools.com/js/js_class_inheritance.asp)[4] , [Polymorphism](https://www.geeksforgeeks.org/polymorphism-in-javascript/)[4]

## Under the Hood

### Engines
Computers cannot understand JavaScript code, to run and execute code we need a way to make this JavaScript code into machine language so that the computer can understand the code.
To do this we use JavaScript engines. These engines will turn JavaScript code into computer readable machine code.

There exists multiple JavaScript engines, typically most browsers will have their own JavaScript engine.
* Chrome -> V8
* Internet Explorer -> Chakra
* Firefox -> SpiderMonkey
* Safari -> Nitro

Let's take a look at how a typical JavaScript engine works:
1. Firstly, the code will be parsed by a parser. A parser reads our code line-by-line and checks for syntax errors. If the parser detects a syntax error it will throw an error and stop execution.
2. Once the parser has parsed the code and found no syntax errors an Abstract Syntax Tree (AST) will be created, the AST is then translated into machine code. This code no longer looks like the familiar JavaScript code that we are used to but instead will look like a set of instructions, these instructions can now be executed by the computer.

![JavaScript Engine](https://media.geeksforgeeks.org/wp-content/uploads/20210910235112/1.PNG)

It is important to note that engines are not only used in browsers. For example, the V8 browser for chrome is used in Node.js

### Just In Time Compilation
A very common way languages compile code is by using the ahead-of-time (AOT) compilation method. Code is transformed into machine code in the compilation stage, this is completed before the execution of the program (In Java we use `javac`). JavaScript uses a method called just-in-time (JIT) compilation. Instead of waiting for the code to be completely compiled before execution, a JavaScript engine will execute code as its compiling. 

## Overall thoughts

Overall, I would say I enjoyed learning/coding in JavaScript. Because JavaScript has similar syntax to Java making it  rather easy to pick up and start programming in. I mainly ran into issues with learning how to incorporate asynchronous programming as I found it hard to understand.

### Pros/Cons

**Pros:**

* JavaScript syntax is somewhat similar to python making it easy to read/write code.
* The language is very popular; this means there is lots of support online and a ton of tools for helping new JavaScript programmers.
* The Language is very versatile, JavaScript can be used for back-end developement with NodeJS or it can be used for front-end using front-end libraries like ReactJS, AngularJS, etc 

**Cons:**

* JavaScript does not support multiple inheritance.
* Because JavaScript is run mainly from the users browser, malicious JavaScript code could have been put on a website and can cause security risks.


## References 

https://www.freecodecamp.org/news/var-let-and-const-whats-the-difference/

https://sentry.io/answers/difference-between-let-and-var-in-javascript/

https://en.wikibooks.org/wiki/JavaScript/Automatic_semicolon_insertion

https://developer.mozilla.org/en-US/docs/Glossary/Primitive

https://developer.mozilla.org/en-US/docs/Glossary/Null

https://www.geeksforgeeks.org/array-data-structure/

https://en.wikipedia.org/wiki/Functional_programming

https://www.w3schools.com/js/js_class_inheritance.asp

https://www.freecodecamp.org/news/how-javascript-implements-oop/

https://www.geeksforgeeks.org/polymorphism-in-javascript/

https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Asynchronous/Introducing

https://www.geeksforgeeks.org/introduction-to-javascript-engines/

https://blog.bitsrc.io/the-jit-in-javascript-just-in-time-compiler-798b66e44143

***




