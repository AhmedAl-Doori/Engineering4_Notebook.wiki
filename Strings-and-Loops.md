## :file_folder: Folder(s): Python  
## :page_facing_up: File(s): [Strings and loops.py](https://github.com/AhmedAl-Doori/Engineering4_Notebook/blob/master/Python/04_Strings%20and%20Loops.py)
NOTE: This program doesn't do anything regarding strings. Please be realistic with the expectations 
The user inputs a sentence and the program prompts two choices: Separate or Split?
#### Separate
This is a function that breaks the String down to the letters. 
for loops in python work by going through a specific object. If that object is list, it iterates through the elements. if it's a string, it iterates through the letters. 
```python
def separate(word):
        for letter in word:
               print(letter)
```
More control over the loop can be achieved with conditionals inside of it. To deal with spaces, add an if statement.
```python
def separate(sentence):
        for letter in sentence:
            if letter == " ":
                print("-")
            else:
               print(letter)
```
#### Split
This uses a function that already exists in python. The function split() returns a list of strings that are separated by the input. By default, the function splits based on spaces found.
```python
def split(sentence):
        return print(sentence.split(" "))
```
### Full Program
I like to start with a while loop so the user can keep running the program.
The program stores user input in choice, then decides which function to call.
```python
#04_Strings and Loops.py
again = True
while again == True:
    
    print("THE SPLITTER PROGRAM")

    choice = input("Would you like to 'split' or 'separate'? ")
    sentence = input("Enter your sentence: ")

    def split(a):
        return print(a.split(" "))

    def separate(b):
        for letter in b:
            if letter == " ":
                print("-")
            else:
               print(letter)

    if choice == "split":
        split(sentence)
    elif choice == "separate":
        separate(sentence)
    else:
        print("I can't do that")

    end = input("Go Again? (Y/N) ")
    if end == "N":
        again = False
    else:
        again = True
```