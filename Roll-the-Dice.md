###  :file_folder: Folder: Python                                  :page_facing_up: File: Roll the Dice.py
Titled "Hello Python", this is the first python program that actually does something. It's simply a random number generator that gives digits between 1-6

**It starts by importing a library that allows it to generate that random numbers**
```python
import random
```
**Then with a simple if statement, it prints the number when the user enters "x"**
```python
if input() == "x":
        z = random.randrange(1,7,1)
	print(z)
```

**Add a while loop to repeat the process and you have a full program!**
```python
import random
l = True
while True:
    print("To Roll the Dice, Press x")
    if input() == "x":
        z = random.randrange(1,7,1)
        print(z)
    else:
        break
```