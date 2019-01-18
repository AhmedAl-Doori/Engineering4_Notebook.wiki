Titled "Hello Python", this is the first python program that actually does something. It's simply a random number generator that gives digits between 1-6

It starts by importing a library that allows it to generate that random numbers
```python
import random
```
Then with a simple if statement, it prints the number when the user enters "x"
```python
if input() == "x":
        z = random.randrange(1,7,1)
	print(z)
```

See the full program [here](https://github.com/AhmedAl-Doori/Engineering4_Notebook/blob/master/Python/Roll%20the%20Dice.py)