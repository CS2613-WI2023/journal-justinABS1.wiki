Matlab is a weakly typed matrix-based programming language designed to analyze and design various systems/products for scientists and engineers.
# Syntax and Semantics
## Declaring Variables
Declaring variables in Matlab is similar to Python, because Matlab is a weakly typed language we do not need to specify the data type of the variable:

 ```matlab
 A = 10;
  ```

 This sets the value of A to 10. We can also choose to remove the semi-colons if we want to print the value of A to the console. 
## Loops
In Matlab we can loop through various data structures, here is the basic syntax of a couple of loops in Matlab:
```matlab
% Loop from 1 to 5 and print each number
for i = 1:5
    disp(i);
end
```
```matlab
% Loop while x is less than 10 and increment x by 2 in each iteration
x = 1;
while x < 10
    disp(x);
    x = x + 2;
end
```
```matlab
% Loop from 1 to 10 with a step of 2 and print each number
for i = 1:2:10
    disp(i);
end
```

## Matrices 
Matlab is a matrix-based language, so it would be useful to know how to create a matrix:
```matlab
% Create a 3x3 matrix filled with zeros
matrix = zeros(3, 3);
```
```matlab
% Create a 2x4 matrix filled with random values
matrix = rand(2, 4);
```
## Commenting
### Single Line commenting
To comment on text in matlab we use the "%" symbol
```matlab
% A = 10 This will do nothing because it is commented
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
1. Anonymous functions: These functions are not stored in the program file but are associated with a variable. These functions accept multiple inputs and will return one output ex: 
    ```matlab
    sqr = @(x) x.^2; % creating the function
    a = sqr(5) % returns 25
    ```
2. Local Functions: These are just like basic functions that you would find in a Python or Java program. It is important to note that these local functions need to be written in the last line of the file.
    ```matlab
        function a = mymean(v,n)
        % MYMEAN Example of a local function.

        a = sum(v)/n;
        end
    ```
3. Nested functions: A nested function is completely contained within another parent function. These functions can access and modify variables defined within their parent functions. 
    ```matlab
    function parent
    disp('This is the parent function')
    nestedfx

    function nestedfx
        disp('This is the nested function')
    end

    end

    ```

4. Private Functions: Mainly used to limit the scope of a function. To create these functions you need to store the file itself within a subfolder with the name `private`. This makes the function only available to other functions/scripts in the folder immediately above `private`.

## Math
Here is some syntax to perform basic mathematical operations:
```matlab
a = 10 + 10; % returns 20
b = 10 - 5; % returns 5 
c = 10 * 5; % returns 50
d = 10/5; % returns 2
```
We can find a couple more examples of built-in mathematical functions [here](https://lo.unisa.edu.au/mod/book/view.php?id=466676&chapterid=74938).

# Data Structures and Libraries
## **Data Structures**
### **Arrays**
An array is a collection of elements of the same type arranged in a specific order. MATLAB supports several types of arrays such as numeric arrays, character arrays, and logical arrays. Example of an array:
![array example](https://media.geeksforgeeks.org/wp-content/uploads/20220721080308/array.png)
It is important to note that in Matlab indexing does **not** start at 0 but instead starts at 1.
### **Matrices**
A matrix is essentially a two-dimensional array where we can identify each element by a pair of indices, usually known as rows and columns. Example of a matrix:

![example of a matrix](https://www.mathworks.com/company/newsletters/articles/matrix-indexing-in-matlab/_jcr_content/mainParsys/image_0.adapt.full.medium.gif/1469941402384.gif)
### **Tables** 
A table is a data structure that stores data in columns, where each column can have different types of data. Here is an example of a table:
```matlab
LastName = ["Sanchez";"Johnson";"Zhang";"Diaz";"Brown"];
Age = [38;43;38;40;49];
Smoker = [true;false;true;false;true];
Height = [71;69;64;67;64];
Weight = [176;163;131;133;119];
BloodPressure = [124 93; 109 77; 125 83; 117 75; 122 80];
patients = table(LastName,Age,Smoker,Height,Weight,BloodPressure)

```
This would create a table that would look like this:
```
    LastName     Age    Smoker    Height    Weight    BloodPressure
    _________    ___    ______    ______    ______    _____________

    "Sanchez"    38     true        71       176       124     93  
    "Johnson"    43     false       69       163       109     77  
    "Zhang"      38     true        64       131       125     83  
    "Diaz"       40     false       67       133       117     75  
    "Brown"      49     true        64       119       122     80  
```

It is important to note that Matlab can implement a lot more data structures but I have already covered a decent amount of them in past journals and think it would be redundant to include them here.
## **Libraries**
Matlab has a plethora of libraries and toolboxes that are available to users but I would like to focus on two of them that I find interesting
### **Simulink**
Simulink is a graphical programming environment that is used for modeling, simulating, and analyzing dynamic systems. Simulink uses block diagrams to model systems. Block diagrams are essentially a way to graphically represent various systems through the use of blocks, arrows, and signals. Each block will represent a mathematical operation (addition, subtraction, derivatives, integration, etc). 

Once a system is created in Simulink, the user can simulate the behavior of the system. This involves specifying various inputs/initial conditions, the user will then be able to observe how their system reacts over some time. This means that various analysis tools such as linearization, optimization, and sensitivity analysis can be done on the system.

Simulink is a powerful tool that is used a lot in today's industries (automotive, aerospace, control systems).

Example of a control system done in Simulink:
![Control System in Simulink](https://ctms.engin.umich.edu/CTMS/Content/Introduction/Simulink/Control/figures/inoutv.png)

Wind turbine simulation done in Simulink
![wind turbine](https://upload.wikimedia.org/wikipedia/commons/thumb/a/ad/Simulink_model_of_a_wind_turbine.tif/lossy-page1-1200px-Simulink_model_of_a_wind_turbine.tif.jpg)
### **Statistics and Machine Learning Toolbox:**
This toolbox provides a variety of functions for data preprocessing, feature extraction, model training, and model evaluation. 

It also includes algorithms such as: 
* linear regression
* logistic regression
* decision trees
* k-nearest neighbors
* k-means clustering
* etc.
### **Computer Vision Toolbox**
This toolbox enables users to process images, process videos, etc. This is useful because it can be used in machine learning applications. 

This toolbox includes functions for: 
* Image filtering
* Feature extraction
* Object detection
* Object traction
* Optical flow
* etc.

This toolbox also offers pre-trained models for object recognition.
# Supported Paradigms
MATLAB supports several programming paradigms, which are different approaches to writing code and organizing program logic. The main programming paradigms supported in MATLAB include:
## Object-Oriented Programming
Matlab supports object-oriented programming. This means programs can be written as collections of classes and objects, basic example of an object:
```matlab
classdef sads
    % Sensor Array Data Set Class
    properties
        Wavelength
        c = 3e8
        NumSensors
        NumSamples
        Data
        Spacing
        SampleRate
        Name
    end
end
```
## Functional Programming
> In computer science, functional programming is a programming 
paradigm where programs are constructed by applying and composing 
functions. It is a declarative programming paradigm in which 
function definitions are trees of expressions that map values to 
other values, rather than a sequence of imperative statements 
which update the running state of the program. (Wikipedia)


## Parallel
Parallel programming involves code that is able to be executed 
concurrently with multiple processors/threads. Matlab can support 
this paradigm using its Computing Toolbox, this toolbox provides 
functions/tools for parallel computing. Example of loops running 
in parallel.
```matlab
matlabpool open 2 % can adjust according to your resources
N = 100;
M = 200;
a = zeros(N,1);
tic;   %  serial (regular) for-loop
for i = 1:N        
    a(i) = a(i) + max(eig(rand(M)));
end
toc;
tic;   %  parallel for-loop
parfor i = 1:N
    a(i) = a(i) + max(eig(rand(M)));
end
toc;
 
matlabpool close
```
## Symbolic
This paradigm involves writing code that can manipulate its own
formulas and program components as if they were plain data. This 
means Matlab supports coding in mathematical operations, 
symbolic equation solving, and symbolic differentiation/integration and can handle various mathematical operands. Using symbolic programming we can define this:
![](https://i.ibb.co/JrYFv92/Screenshot-2023-04-05-144852.png) 

as the following: 
```matlab
% Define a piecewise function that described turbine power.
syms Per C_1 C_2 k u u_c u_f u_r 
Pe = piecewise(u < u_c, 0, u_c <= u <= u_r, C_1 + C_2 * u^k, (u_r <= u) <= u_f, Per, u_f < u, 0)
```


# Under the hood


Under the hood, Matlab is implemented 3 languages:
* C
* C++
* Java

## Interpreter
Matlab also uses Just-In-Time (JIT) compilation. The Matlab interpreter will read and interpret commands line-by-line. The interpreter then converts the Matlab code into abstract syntax trees (AST), these ASTs are used for further processing and are useful for optimization. 

## JIT compilation
As previously mentioned, Matlab used JIT compilation, this compilation technique dynamically compiles Matlab code into machine code at runtime. This makes program execution more efficient. The machine code created by the JIT compilation is cached for future use. This cached code can be re-used to help improve the performance of Matlab code.
## Memory Management
Matlab has a memory management system that manages memory allocation/deallocation. Matlab also has garbage collection, which will reclaim memory that is no longer being used, this helps prevent memory leakage and makes sure Matlab is using memory efficiently.
## Matlab Compiler
Matlab also has a compiler that can let you convert your Matlab code into executables that can be run on any computer even if Matlab is not yet installed. This works because the compiler will compile the Matlab code into machine code and will package the machine code into an executable.


# Final thoughts
I enjoyed Matlab, I think this is my second favorite next 
to Python. Matlab's syntax is rather simple making learning this 
language enjoyable. Not to mention, the Matlab documentation is 
well done, there might not be a ton of video support 
regarding Matlab, but their official documentation/forums are 
extremely helpful. I think I will continue to learn Matlab as I 
find the Computer Vision/Machine learning libraries  
interesting. Although, I could probably learn those in Python just 
as easily.
# References
https://www.mathworks.com/help/matlab/matlab_prog/anonymous-functions.html

https://www.mathworks.com/help/matlab/matlab_prog/local-functions.html

https://www.mathworks.com/help/matlab/matlab_prog/nested-functions.html

https://lo.unisa.edu.au/mod/book/view.php?id=466676&chapterid=74938

https://www.mathworks.com/help/matlab/learn_matlab/matrices-and-arrays.html

https://www.mathworks.com/products/simulink.html

https://www.mathworks.com/help/simulink/

https://www.mathworks.com/help/matlab/matlab_prog/create-a-table.html

https://en.wikipedia.org/wiki/Simulink

https://www.mathworks.com/products/statistics.html

https://www.mathworks.com/help/stats/

https://www.mathworks.com/products/computer-vision.html

https://www.mathworks.com/help/vision/

https://en.wikipedia.org/wiki/Functional_programming

https://www.mathworks.com/company/newsletters/articles/introduction-to-object-oriented-programming-in-matlab.html

https://en.wikipedia.org/wiki/Symbolic_programming

https://www.mathworks.com/products/parallel-computing.html

https://en.wikipedia.org/wiki/Parallel_computing

https://www.mathworks.com/help/parallel-computing/getting-started-with-parallel-computing-toolbox.html

https://www.mathworks.com/matlabcentral/fileexchange/22809-getting-started-with-parallel-computing-using-matlab

https://www.mathworks.com/help/symbolic/evaluating-the-average-power-delivered-by-a-wind-turbine.html

https://www.mathworks.com/products/matlab/performance.html

https://blogs.mathworks.com/loren/2006/05/10/memory-management-for-functions-and-variables/

https://www.mathworks.com/help/matlab/matlab_prog/loop-control-statements.html
