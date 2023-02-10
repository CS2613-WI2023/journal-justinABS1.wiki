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
Comments are ignored, and will not be executed:
## Data Structures & Libraries
structures:
### **Arrays**

An array is a data structure that allows a variable to hold more than 1 value, arrays in JavaScript can hold a mixture of different types of variables (integers, strings, etc)

We can access information within the array through its indices. An indice is simply the position of a cell that is found within the array.


![Example of an Array](https://www.google.com/url?sa=i&url=https%3A%2F%2Fwww.geeksforgeeks.org%2Farray-data-structure%2F&psig=AOvVaw3Hfxxm0tA5IG2YXzWJ_bgw&ust=1676146915320000&source=images&cd=vfe&ved=0CBAQjRxqFwoTCLiL0P3ji_0CFQAAAAAdAAAAABAE)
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


Hash table/map
linked list
trees
queues
libraries:

## Supported Paradigms
test
## Under the Hood
talk about use of semi-colons
## References 

https://www.freecodecamp.org/news/var-let-and-const-whats-the-difference/

https://sentry.io/answers/difference-between-let-and-var-in-javascript/

https://en.wikibooks.org/wiki/JavaScript/Automatic_semicolon_insertion

https://developer.mozilla.org/en-US/docs/Glossary/Primitive

https://developer.mozilla.org/en-US/docs/Glossary/Null


