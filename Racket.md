# Introduction

# Syntax & Semantics
### **Functions**   
Functions may also be referred to as procedures. The functions require a name to    
point to the procedure when called during runtime, followed by the input parameters (if any)   
 Finally, it may return the value. In this example, we see    a function names "add1" it takes   
 "number" as input and then inserts it into the function occupying the body   
which operates "+" (addition) between the parameters number and the number 1
```
(define (add1 number)
  (+ 1 number)
  )
```

Functions may be called as follows
```
(add1 2) # returns 3!
```






### **Variables**   
   
Declaring variables :
```
(define myInt 10)
```
**Racket** relies on functions to "point" (for lack of a better term) to a value.   
 In this case we can consider myInt an integer, however - what we are seeing is essentially a function that returns the value 10 when called.   
 I consider this to be a variable, because in other languages, a variable is essentially a tiny function that points to a value

We can call a variable using the following syntax
```
myInt
```
### **Printing**
Using the syntax above, we will actually print the value pointed to by our variable name   
using the following syntax, we are calling the variable inside of a function, this will not print the value but it will 
call its value 
```
(add1 myInt) # returns 11!
```
we can also print using the following syntax , the built in function _write_
```
(write "Hello World") # prints Hello World
```
### **Conditionals**
Conditionals are referenced by using the keyword "cond"   
In this example, we can see that after our conditional function is opened,   
 we have a boolean function (empty? parameter) followed by a return argument   
This is analogous to an if statement (and base case) ,   
 followed by an else statement that calls the above function 
```
 (define (function parameter)
   (cond
     [(empty? parameter) empty] # Boolean
     [else 
                 (add1 (first parameter))
                 
           ]
     )
   )
```

### **Looping**
Loops in **Racket** are best accomplished recursively. By creating a recursive function with a base case (naturally),    
We can still accomplish a O(n) algorithm
```
 (define (function parameter)
   (cond
     [(empty? parameter) empty] # Boolean
     [else (cons
                 (add1 (first parameter))
                 (function (rest parameter))
                 )
           ]
     )
   )
```






# Data Structures & Libraries

### **Pairs**
Pairs simply hold two values, the word value of course being broad in its meaning   
compared to other languages, because they are all functions with return values,   
therefore a pair may often contain two functions, as shown in the recursive function below

```
(cons
  (add1 (first parameter))
  (function (rest parameter))
 )
```
### **Lists**
Lists are made up of linked pairs. This is similar to linked lists in Java.  It is often used in iteration (and/or) recursion.  
In practice , they are just like lists in python, values can be taken from particular indices, elements can be appended and removed
```
(list-ref (list 1 2 3) 0)
> 1
```

### **Vectors**
Vectors are much like lists except they are optimal for larger lengths and random accessing
The lengths of vectors are always fixed

### **Hashtables**
Hashtables are conceptually the same as they are in other languages. The keys are mapped to values. They canbe made mutable or immutable

### **Structure Types**
I like to think of structure types similarly to arrayLists in Java. They can contain different data types, and they have the best getter/setter style syntax 

### **Classes**
Classes are hardly used in Racket. If a programmer is using classes, they may want to consider using another language. However there are   
always work-arounds. A class is an address that points to addresses with values. This can be done with functional programming using the data structures  
listed above
# Under the Hood




# Supported Paradigms
# Conclusion & Observations