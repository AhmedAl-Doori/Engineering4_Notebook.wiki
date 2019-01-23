## :file_folder: Folder(s): Python  
## :page_facing_up: File(s): [03_Quadratic Solver.py](https://github.com/AhmedAl-Doori/Engineering4_Notebook/blob/master/Python/03_Quadratic%20Solver.py), and [03.1_Quadratic Solver.py](https://github.com/AhmedAl-Doori/Engineering4_Notebook/blob/master/Python/03.1_Quadratic%20Solver.py)

The quadratic formula is used to solve quadratic equations in **standard form**:  ![](https://latex.codecogs.com/gif.latex?ax%5E%7B2%7D%20&plus;%20bx%20&plus;%20c)

It uses the discriminant, which helps determine the number of solutions available for the equation.  **Discriminant**: d =  ![](https://latex.codecogs.com/gif.latex?%5Csqrt%7Bb%5E%7B2%7D%20-4ac%7D). If d > 0, there are two solutions. if d = 0, there's one solution. If d < 0, there are no solutions.

**Quadratic Formula**: ![](https://latex.codecogs.com/gif.latex?%5Cfrac%7B-b%5Cpm%20%5Csqrt%7Bb%5E%7B2%7D%20-4ac%7D%7D%7B2a%7D)

### The Solver
The best way to code this equation solver is to structure its framework around the value of the discriminant. When that is taken care of, the rest is just writing mathematical expressions right from the formulas.
```python
#basic framework
if d < 0:
    print("NO REAL SOLUTIONS")
else:
    if(firstSolution not = secondSolution):
        print("The first solution is: blank")
        print("The second solution is: blank")
    else:
        print("The ONLY solution is: blank")
```
The program will interact with the user and take the input values to the formulas
```python
print("Quadratic Solver")
print("Put equation in standard form: ax^2 + bx + c = 0")
a = float(input("a = "))
b = float(input("b = "))
c = float(input("c = "))

d = b**(2) - (4*a*c)
````
```python
firstSolution = (-b + d**(1/2))/(2*a)
secondSolution - (-b - d**(1/2))/(2*a)
```
In the final program, I create a list of solutions and call them depending on the index number. The principle is still the same.
```python
#03_Quadratic Solver.py
print("Quadratic Solver")
print("Input coefficients ax^2 + bx + c = 0")
a = float(input("a = "))
b = float(input("b = "))
c = float(input("c = "))

d = b**(2) - (4*a*c)
if d < 0:
    print("NO REAL SOLUTIONS")
else:
    solutions = [ (-b + d**(1/2))/(2*a),(-b - d**(1/2))/(2*a)]
    if solutions[0] != solutions[1]:
        print("The first solution is: {0}".format(solutions[0]))
        print("The second solution is: {0}".format(solutions[1]))
    else:
        print("The ONLY solution is: {0}".format(solutions[0]))
```
### Improvised 03.1
This one uses a function for discriminant to keep the code clean
```python
#03.1_Quadratic Solver.py
print("Quadratic Solver")
print("Input coefficients ax^2 + bx + c = 0")
a = float(input("a = "))
b = float(input("b = "))
c = float(input("c = "))

def discriminant(x,y,z):
    return y**(2)-(4*x*z)
    
d = discriminant(a,b,c)
if d < 0:
    print("NO REAL SOLUTIONS")
else:
    solutions = [ (-b + d**(1/2))/(2*a),(-b - d**(1/2))/(2*a)]
    if solutions[0] != solutions[1]:
        print("The first solution is: {0}".format(solutions[0]))
        print("The second solution is: {0}".format(solutions[1]))
    else:
        print("The ONLY solution is: {0}".format(solutions[0]))
```
