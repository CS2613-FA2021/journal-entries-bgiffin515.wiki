# Syntax & Semantics

### Keywords

### Variables
MATLAB is a dynamically typed language - This means that the type checking of variables is done at runtime instead of at compile time

The following data types can be used as variables : 
- char
- complex
- double (floating point)
- single (floating point)
- integer
- logical
- struct

```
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

No key words are needed to declare variables. 

### Functions
Functions in MATLAB are often saved in other files. However they can be placed at the very bottom of script.
MATLAB functions also have their own local variables. This means that the functions always return a value. However there is no return statement, 
instead, in the function declaration, we must declare which variable(s) will be returned.

Recursion can be used in MATLAB functions very easily

### Loops

**For loops** in MATLAB are very similar to those in other languages from this course (with the exception of Racket).
For loops simply have an iterable integer that is incremented within a range. In MATLAB, there is no zeroth 
index. Loops must be closed with an "end" statement, rather than being closed with curly brackets or 
indentation. 

**While loops** are also a common feature in MATLAB, they are similar to for loops , but they do not necessarily increment any variables,
instead they will keep looping while a certain condition is true.

### Conditionals
Conditional statements enable the programmer to control which blocks of code are executed at run time.
"If statements" require a Boolean expression wrapped in parenthesis followed by a body of code.
Similarly to loops, they require one end statement at the end (even if there are elseif statements)

### Arithmetic
MATLAB is essentially a powerful calculator - Arithmetic can be done with values only (no variables)
There are many mathematical functions that can be used to perform fairly sophisticated expressions
- Addition
- Subtraction
- Multiplication
- Power functions
- Division
- Calculus
- Trigonometry
- Linear Algebra

### Plotting/Graphing



















# Data Structures & Libraries

# Supported Paradigms


# Under the Hood