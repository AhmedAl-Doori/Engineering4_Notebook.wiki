> Pure mathematics is, in its way, the poetry of logical ideas. - Einstein
##  :file_folder: Folder: Python  :arrow_right:   :page_facing_up: File: 02_Calculator.py,and 02.1_Calculator.py
Every student learning a programming language has been asked, at some point, to write something that does operations. It's a very useful practice that can be done in different ways.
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
This is the [full program](https://github.com/AhmedAl-Doori/Engineering4_Notebook/blob/master/Python/02_Calculator.py)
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

