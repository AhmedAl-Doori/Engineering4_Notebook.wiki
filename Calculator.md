> Pure mathematics is, in its way, the poetry of logical ideas. - Einstein
## :file_folder: Folder(s): Python    
## :page_facing_up: File(s): [02_Calculator.py](https://github.com/AhmedAl-Doori/Engineering4_Notebook/blob/master/Python/02_Calculator.py), and [02.1_Calculator.py](https://github.com/AhmedAl-Doori/Engineering4_Notebook/blob/master/Python/02.1_Calculator.py)
Every student learning a programming language has been asked, at some point, to write a program that does operations with numbers. It's a very useful practice that can be done in different ways.
Python follows order of operations and calculates numbers based on the type of the variables given. 
```python
float a
float b
a / b #gives more accurate value than below

int c 
int d 
c / d
```
**With this in mind, here are the different ways a calculator can be coded:**
### Method 1: Print Operations
Takes the variable values from the user and prints out the results of the different operations

```python
print(a+b)
print(a*b)
print(a-b)
#and so on...
```
The program uses print formatting to inject the values inside string statements so the user can see what's going on
```python
print('a + b = {s}'.format(s = a+b))
```

The calculator takes data from the user so input() will be useful. However, it needs to be converted from string
```python
a = float(input("Enter first number "))
b = float(input("Enter second number "))
```
This is the full program
```python
#02_Calculator.py
while True:
    a = float(input("Enter first number "))
    b = float(input("Enter second number "))
    print("a + b = {s}".format(s=a+b))
    print("a - b = {d}".format(d=a-b))
    print("a * b = {p}".format(p=a*b))
    print("a / b = {q}".format(q=a/b))
    print("a % b = {m}".format(m=a%b))
    print(" ")
```
### Method 2: One Function and Nested Ifs
instead of doing everything in the print, it's easier to define a separate function that does all the work then just call it. 
```python
def calculate(a,b,operation):
   if operation =="+":
        return a + b
   elif operation == "-":
        return a - b
```
In this case, myFunction takes three arguments: x (the first number), y (second number), and z(an integer); Which is used to specify the operation.
```python
    def myFunction(x,y,z):
        if(z==1):
            return x+y
        elif(z==2):
            return x-y
        elif(z==3):
            return x*y
        elif(z==4):
            return x/y
        elif(z==5):
            return x%y
```
That's the only difference. Just call the function in the print and that's it...
```python
#02.1_Calculator.py
while True:
    def myFunction(x,y,z):
        if(z==1):
            return x+y
        elif(z==2):
            return x-y
        elif(z==3):
            return x*y
        elif(z==4):
            return x/y
        elif(z==5):
            return x%y

    a = float(input("Enter first number "))
    b = float(input("Enter second number ")

    print("a + b = {0}".format(myFunction(a,b,1)))
    print("a - b = {0}".format(myFunction(a,b,2)))
    print("a * b = {0}".format(myFunction(a,b,3)))
    print("a / b = {0}".format(myFunction(a,b,4)))
    print("a % b = {0}".format(myFunction(a,b,5)))
    print(" ")
```
### Method 3: Separate Functions 
have each operation as a function and call them all 
```python
def addition(x,y):
    return x+y
def multiplication(x,y):
    return x*y
```
the full program will be easier because all the printing is happening inside the functions:
```python
def mySum(x,y):
    print("a + b = {0}".format(x+y))
def myDifference(x,y):
    print("a - b = {0}".format(x-y))
def myProduct(x,y):
    print("a * b = {0}".format(x*y))
def myQuotient(x,y):
    print("a / b = {0}".format(x/y))

a = float(input("Enter the first number... a = "))
b = float(input("Enter the second number... b = "))
mySum(a,b)
myDifference(a,b)
myProduct(a,b)
myQuotient(a,b)
```
Here's the code inside the IDE with output below
![](https://github.com/AhmedAl-Doori/Engineering4_Notebook/blob/master/Documentation/02_Calculator.PNG|750*750)
### Extra: User Controlled
