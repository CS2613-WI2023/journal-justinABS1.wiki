Matlab is a weakly typed matrix-based programming language designed to analyze and design various systems/products for scientists and engineers.
# Syntax and Semantics
## Declaring Variables
Declaring variables in Matlab is similar to python, because Matlab is a weakly typed language we do not need to specify the data type of the variable:

 ```matlab
 A = 10;
  ```

 This sets the value of A to 10. We can also choose to remove the semi-colons if we want to print the value of A to the console. 
 [With semi-colons](https://ibb.co/wRj78ty)
 [Without semi-colons](https://ibb.co/wRj78ty)
## Commenting
### Single Line commenting
To comment text in matlab we use the "%" symbol
```matlab
% A = 10 this will do nothing because it is commented
A = 10; % not commented out, A = 10
```
### Multi-line comments
```matlab
%{
This
is
a
multi-line
comment
%}
```
## Functions
Matlab has 4 types of functions
1. Anonymous functions: These functions are not stored in the program file but are actually associated with a variable. These functions accept multiple inputs and will return one output ex: 
    ```matlab
    sqr = @(x) x.^2; % creating the function
    a = sqr(5) % returns 25
    ```
2. Local Functions: These are just like your basic functions that you would find in a python or java program. It is important to note that these local functions need to be written in the last line of the file.
    ```matlab
        function a = mymean(v,n)
        % MYMEAN Example of a local function.

        a = sum(v)/n;
        end
    ```
3. Nested functions: A nested function is completely contained within an another parent function. These functions can access and modify variables defined within their parent functions. 
    ```matlab
    function parent
    disp('This is the parent function')
    nestedfx

    function nestedfx
        disp('This is the nested function')
    end

    end

    ```

4. Private Functions: Mainly used to limit the scope of a function. To create these functions you need to store the file itself iwthin a subfolder with the name `private`. This makes the function only available to other functions/scripts in the folder immediately above `private`.

explain their differences and give some code examples on creating them
## Math
Here is some syntax to perform basic mathematical operations:
```matlab
a = 10 + 10; % returns 20
b = 10 - 5; % returns 5 
c = 10 * 5; % returns 50
d = 10/5; % returns 2
```
We can find a couple more examples of built in mathematical functions [here](https://lo.unisa.edu.au/mod/book/view.php?id=466676&chapterid=74938).

# Data Structures and Libraries
## Data Structures
### Matrices
### Arrays
### Cell Arrays
### Stacks/Queues
### Time Series
## Libraries
### Simulink
### Machine learning libraries
# Supported Paradigms

# Under the hood

# References
https://www.mathworks.com/help/matlab/matlab_prog/anonymous-functions.html

https://www.mathworks.com/help/matlab/matlab_prog/local-functions.html

https://www.mathworks.com/help/matlab/matlab_prog/nested-functions.html

https://lo.unisa.edu.au/mod/book/view.php?id=466676&chapterid=74938

https://www.mathworks.com/help/matlab/learn_matlab/matrices-and-arrays.html

https://www.mathworks.com/products/simulink.html

https://www.mathworks.com/help/simulink/

