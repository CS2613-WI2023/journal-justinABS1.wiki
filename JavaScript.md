Matlab is a weakly typed matrix-based programming language designed to analyze and design various systems/products for scientists and engineers.
# Syntax and Semantics
add matrix creation, loops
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
## **Data Structures**
### **Arrays**
An array is a collection of elements of the same type arranged in a specific order. MATLAB supports several types of arrays such as numeric arrays, character arrays, and logical arrays. Example of array:
![array example](https://media.geeksforgeeks.org/wp-content/uploads/20220721080308/array.png)
It is important to note that in Matlab indexing does **not** start at 0 but instead starts at 1.
### **Matrices**
A matrix is essentially a two-dimensional array where we can identify each element by a pair of indices, usually known as rows and columns. Example of matrix:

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

It is important to note that Matlab can implement a lots more data structures but I have already covered a decent amount of them in past journals and think it would be redundant to include them here.
## **Libraries**
Matlab has a plethora of libraries and tool boxes that are available to users but I would like to focus on two of them that I find interesting
### **Simulink**
Simulink is a graphical programming environment that is used for modeling, simulating, and analyzing dynamic systems. Simulink uses block diagrams to model systems. Block diagrams are essentially a way to graphically represent various systems through the use of blocks, arrows and signals. Each block will represent a mathematical operation (addition,substraction,deriviatives,integration,etc). 

Once a system is created in Simulink, the user can simulate the behavior of the system. This involves specifiying various inputs/initial conditions, the user will then be able to observe how their system reacts over a period of time. This means that various analyzation tools such as: linearization, optimization and senstivity analysis can be done on the system.

Simulink is a powerful tool that is used a lot of todays industries (automotive,aerospace,control systems).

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

This toolbox inclues functions for: 
* Image filtering
* Feature extraction
* Object detection
* Object traction
* Optical flow
* etc.

This toolbox also offers pre-trained models for object recognition.
# Supported Paradigms

# Under the hood

# Final thoughts
I really enjoyed Matlab, I think this is my second favorite next to Python. Matlab's syntax is rather simple making learning this language enjoyable. Not to mention, the Matlab documentation is really well done, there might not be a ton of video support regarding Matlab, but their official documentation/forums are extremely helpful. I think I will continue to learn Matlab as I find the Computer Vision/Machine learning libraries really interesting. Although, I could probably learn those in Python just as easily.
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