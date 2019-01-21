###  :file_folder: Folder: Python  :arrow_right:   :page_facing_up: File: Roll the Dice.py
Titled "Hello Python" on the class assignments, this is the first python program that actually does something instead of printing strings on a screen. It's simply a random number generator that outputs digits between 1-6

**I started by importing a library that allows random number generation**
```python
import random
```
**the function randrange() is executed when the condition of the if statement is true, and that's when the user inputs "x"**
```python
if input() == "x":
        z = random.randrange(1,7,1)
	print(z)
```

**Add a while loop to repeat the process and the program is done!**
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