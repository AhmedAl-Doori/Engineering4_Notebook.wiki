## :file_folder: Folder(s): Python  
## :page_facing_up: File(s): [Roll the Dice.py](https://github.com/AhmedAl-Doori/Engineering4_Notebook/blob/master/Python/Roll%20the%20Dice.py)
Titled "Hello Python" on the class assignments, this is the first python program that involves some logic instead of printing a string on a screen. It's simply a random number generator that outputs digits between 1-6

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
#Roll the Dice.py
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