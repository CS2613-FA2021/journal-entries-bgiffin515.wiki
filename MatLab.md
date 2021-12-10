# Syntax & Semantics


### Variables
>**MATLAB** is a dynamically typed language - This means that the type checking of variables is done at runtime instead of at compile time

>>The following data types can be used : 
>>>
>- char
>- complex
>- double (floating point)
>- single (floating point)
>- integer
>- logical
>- struct


```MATLAB
mychar = 'H'; %char
my_char_array = "Hello World"; % char array/string
z = complex(3,4); % Complex Number
my_double = double(3.14); % Double
my_single = single(3.14); % Single
my_signed_integer = int8(-10); %Integer
my_unsigned_integer = uint8(10); %Unsigned Integer
my_logical_boolean = ~(0==0.1); % Boolan (0,1)
my_struct.x = 10; % struct field (x) -> struct value: 10
my_struct.y = 30; % struct field (y) -> struct value: 30
```

No key words are needed to declare variables,
Keywords can be used to type cast such as "double".

### Functions
> Functions in MATLAB are often saved in other files. However they can be placed at the very bottom of script.
**MATLAB** functions also have their own local variables. This means that the functions often return a value unless they are meant to plot or print. However, there are return statements used, 
instead, in the function declaration, we must declare which variable(s) will be returned.
>> Shown in the code below is a function I used for the MATLAB assignment
>> This function takes a file with multiple cities, and the index of one of the cities 
>> which then returns the city name
```MATLAB
function [City] = get_city(file,num)
 City = file(num,1);
 City = string(table2cell(City(1,1)));
end

```
>**MATLAB** also supports recursive functions
```MATLAB
function [x_minus] = count_down(x)
    if (x==0)
        disp(0)
    else
        disp(x)
        count_down(x-1);
    end
end
```
### Loops

> **For loops** in **MATLAB** are very similar to those in other languages from this course (with the exception of Racket).
For loops simply have an iterable integer that is incremented within a range. In **MATLAB**, there is no zeroth 
index. Loops must be closed with an "end" statement, rather than being closed with curly brackets or 
indentation. 
```MATLAB
for i =0:10
    disp(i)
end
```

>**While loops** are also a common feature in **MATLAB**, they are similar to for loops , but they do not necessarily increment any variables,
instead they will keep looping while a certain condition is true.

```MATLAB
r=0;
while (r<140)
    r= randi([0 150]);
    disp('WHILE LOOP RUNNING')
end
disp('WHILE LOOP DONE')
```

### Conditionals (_[source](https://cdn.educba.com/academy/wp-content/uploads/2019/10/Matlab-example1.png)_)

Conditional statements enable the programmer to control which blocks of code are executed at run time.
"If statements" require a Boolean expression wrapped in parenthesis followed by a body of code.
Similarly to loops, they require one end statement at the end (even if there are elseif statements)

![](https://cdn.educba.com/academy/wp-content/uploads/2019/10/Matlab-example1.png)


### Arithmetic (_[Source](https://electricalworkbook.com/wp-content/uploads/2018/09/arithmetic_program_web.png)_)
**MATLAB** is often referred to as a powerful calculator - Arithmetic can be done with values only (no variables)
There are many mathematical functions that can be used to perform fairly sophisticated expressions
- Addition
- Subtraction
- Multiplication
- Power functions
- Division
- Calculus
- Trigonometry
- Linear Algebra

![](https://electricalworkbook.com/wp-content/uploads/2018/09/arithmetic_program_web.png)

### Plotting/Graphing _([source](https://www.mathworks.com/help/matlab/ref/plot.html))_

>**MATLAB** is often used for engineering
 purposes such as data science and signal processing.   
>>In my Electrical Engineering courses    
we often use MATLAB to plot and analyze sinusoids   

![](https://www.mathworks.com/help/examples/graphics/win64/CreateLinePlotExample_01.png)




# Data Structures & Libraries 

### Matrices (_[source1](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRWKfIYHf522BzrQ066ES029RG_AOnyZKIdFA&usqp=CAU)_) (_[source2](https://www.mathworks.com/help/examples/matlab/win64/nddemo_02.gif)_)

![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRWKfIYHf522BzrQ066ES029RG_AOnyZKIdFA&usqp=CAU)   
>**MATLAB **is in fact short for "Matrix Laboratory"    
matrices allow us to store values in multiple dimensions,   
enabling sophisticated engineering and mathematical equations   
to be solved.   
>> Matrices in MATLAB are the most basic data structure.     
They are a 2 dimensional arrays arranged in rows and columns

   
   


### Arrays ([_Source_](https://www.mathworks.com/help/examples/matlab/win64/nddemo_02.gif))
> Arrays are a data structure that encompasses the Matrix data structure     
however Arrays can be 1...n dimensional   
![](https://www.mathworks.com/help/examples/matlab/win64/nddemo_02.gif)   
### Tables ([_Source_](https://www.excel-easy.com/examples/images/xml/excel-file.png))
![](https://www.excel-easy.com/examples/images/xml/excel-file.png)
> Tables can be made by reading data from a file   
using the readtable function

### Libraries ([_Source_](https://media4.giphy.com/media/xwnz5D95v14oo/giphy.gif))
![](https://media4.giphy.com/media/xwnz5D95v14oo/giphy.gif)
> Libraries in MATLAB can be accessed using the Library Browser built into   
the MATLAB environment. These Libraries can include functionality that   
is very sophisticated and would be time-costly on the programmer to   
write manually. **Examples include**:   
- Derivative/Integrator packages
- Bit Operations
- Matrix Operations
- Many more !



# Supported Paradigms
> MATLAB is referred to as a multi-paradigm programming language   
> The Following programming paradigms are supported:
>> **Functional Programming**
MATLAB enables the programmer to build a program constructed by composing functions. The functions are defined by expressions that map values to other values.   
As a programming language often used in Academia, functional programming   
allows expressions influenced by lambda calculus

```MATLAB
a = 1.3;
b = .2;
c = 30;
parabola = @(x) a*x.^2 + b*x + c;
```
>> **Imperative Programming**
Imperative programming can be compared to   
the use of imperative mood in regular languages.
This means the statements can change the program's state.

```MATLAB
f_x = 2 *x +1
```
>> **Procedural Programming** ([_Source_](https://qualidian.com/wp-content/uploads/2020/05/20200513-featured-image-1024x512.jpg))
Procedural programming allows the programmer to define   
a series or structure of computations that are executed   
until the desired results are accomplished
![](https://qualidian.com/wp-content/uploads/2020/05/20200513-featured-image-1024x512.jpg)

>> **Object Oriented Programming** ([_Source_](https://www.mathworks.com/products/matlab/object-oriented-programming/_jcr_content/mainParsys/band_1981140664_copy_1348844862/mainParsys/columns/2/image_1551718569_cop.adapt.1200.medium.gif/1614191433843.gif))
MATLAB supports the use of programmer defined objects.   
Meaning the programmer can create objects that contain data   
in the form of attributes, and they contain functions   
often referred to as methods   
![](https://www.mathworks.com/products/matlab/object-oriented-programming/_jcr_content/mainParsys/band_1981140664_copy_1348844862/mainParsys/columns/2/image_1551718569_cop.adapt.1200.medium.gif/1614191433843.gif)



# Under the Hood ([_Source_](https://media.wired.com/photos/5c9ba67d1e34481170ef2bcd/16:9/w_2400,h_1350,c_limit/Culture_Matrix_RedPillBluePill-1047403844.jpg))   
![](https://media.wired.com/photos/5c9ba67d1e34481170ef2bcd/16:9/w_2400,h_1350,c_limit/Culture_Matrix_RedPillBluePill-1047403844.jpg)
> **MATLAB ENV has plenty of unique features **  
>> Variable window allowing for the user to open up tables and other visual data structures   
   
>> Command Window where functions can be made without adding code to the script   
   
>> File Directory Tree is available for the programmer   
   
>> Variables are saved between run times (This can cause varying results if not careful)   


   
> **Interpreted Language**   
>> MATLAB is an interpreted language therefore   
>> It does not break the code down into machine code
>>  rather , it gets executed by another program
    

# Observations
> MATLAB is the first programming language I have ever learned.   
I would not advise this for those who want to understand   
computer science holistically. In my experience,   
MATLAB is the most useful language for electrical engineering purposes.   
The sophisticated mathematical and graphing functions allows for       
the programmer to eloquently do signal processing and analyzing experimental data.
