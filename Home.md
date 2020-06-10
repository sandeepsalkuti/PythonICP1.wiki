# Python ICP1:

### 1. State differences between Python 2 and Python 3 version.
Solution:
Major differences between Python2 and Python3 are:

1)Function print: print statement in python3 is done using print function( print() ) whereas in python2 it is done using print statement.

2)Division of integers: python3 has improved integer division comapred to python2 like in python3 you will get float value upon division whereas in python2 you will get integer value.

3)Iteration: range() is introduced in python3  for iteration whereas xrange() is used for iteration in python2.

4)Variables Leak: Value of variables never change in python3 whereas value of global variable changes in for loop in python2.

5)Unicode:In python3 default storing of string is unicode whereas in python2 we need to define unicode string with 'u'.

### 2. i)Input the string “Python” as a list of characters from console, delete at least 2 characters, reverse the resultant string and print it.
Solution:
In this task take user input for sample "python" and delete any two characters for example I deleted starting two characters by using slice operation and at the end reversed the final string using slice operation like start at end of string and end at position 0 like moving one step backwards.I have attached sample screenshot below.
![](https://github.com/sandeepsalkuti/PythonICP1/blob/master/screenshots/q2.JPG)

### ii)Take two numbers from user and perform arithmetic operations on them.
Solution: 
In this task program takes input from user basically two numbers and performs all basic arithmetic operations namely addition,subtraction,multiplication,division,modulus,exponentiation and floor division.I have attached sample screenshot of code and output.
![](https://github.com/sandeepsalkuti/PythonICP1/blob/master/screenshots/q2-2.JPG)

 ### 3) Write a program that accepts a sentence and replace each occurrence of ‘python’ with ‘pythons’ without using regex
Solution:
Task says Without using regex we need to accept sentence from user and replace a string 'python' with 'pythons' which can be done by using replace method applied on input string taken from user where I am verifying with if statement of keyword existence in sentence if not requests user to give sentence with python including in it.Working code and screenshot of output is attached below.
![](https://github.com/sandeepsalkuti/PythonICP1/blob/master/screenshots/q3.JPG)