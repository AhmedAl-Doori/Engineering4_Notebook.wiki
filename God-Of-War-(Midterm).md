![Kratos](https://github.com/AhmedAl-Doori/Engineering4_Notebook/blob/master/Midterm/Kratos-killin-hades.jpg)
>Photo captured during gameplay

This was made using pygame, a library that comes with python used specifically to display things and control them. I decided to create a God of War theme because why not?
### Planning 
The assignment was essentially to display random rectangles on a black screen but I chose blood spots on a Kratos background. The blood image size has to be scaled to get the effect and it can be done by code.
### Setup
First, I imported the libraries necessary for the program to work. 
```python 
import pygame
from random import randint
```
Now it's time to setup the display with the help of pygame. The most basic steps include initializing the screen and the resolution. I assigned the width and height as variables. It's NOT mandatory to do so...
```python
pygame.init()
displayHeight = 600
displayWidth = 800
#pygame.display.set_mode((displayWidth,displayHeight))
```
The game will need a title and it's done by set_caption(). It's also important to store set_mode() into a variable in order to use it in future functions. Note: Despite using an image background later, I still filled it to avoid errors.
```python
pygame.display.set_caption("GOD OF WAR (game of the year edition)")
gameDisplay = pygame.display.set_mode((displayWidth,displayHeight))
gameDisplay.fill(white)
```
### Image Functions
To load the images, they have to be saved in the same directory of the .py file. Scaling the images is a good idea too!
```python
#loads the images
kratosImg = pygame.image.load('godofwar.jpeg')
bloodImg = pygame.image.load('blood.png')
#scales it
scaledBloodImg = pygame.transform.scale(bloodImg,(5,5))
```
To modify the positioning of the image and get the scattering blood spot effect, it's better to use a function. Inside the function, I use blit which takes the image variable and a tuple (x,y) of its position then plants it on the screen.
```python
def kratos(a,b):
    gameDisplay.blit(kratosImg, (a,b))
def blood(a,b):
    gameDisplay.blit(scaledBloodImg, (a,b))
```
### The While Loop
This is the final piece of the program. The while loop is responsible for scattering the blood and updating the screen every time it runs. The image position function is called inside the loop and it prints the image at a random spot in the screen.
```python
while count <= 500:
    blood(randint(0,800),randint(0,600))
    rectCount= rectCount+1
    pygame.display.update()
```
pygame also doesn't know how to quit. So the programmer needs to tell it how to using a while loop.
```python
#closes if the user clicks on the x at the corner.
while True:
    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            pygame.quit()
            quit()
```
### Full Program
```python
import pygame
from random import randint
pygame.init()

displayHeight = 600
displayWidth = 800

kratosImg = pygame.image.load('godofwar.jpeg')
def kratos(a,b):
    gameDisplay.blit(kratosImg, (a,b))

bloodImg = pygame.image.load('blood.png')
def blood(a,b):
    gameDisplay.blit(pygame.transform.scale(bloodImg,(5,5)), (a,b))

gameDisplay = pygame.display.set_mode((displayWidth,displayHeight))
pygame.display.set_caption("GOD OF WAR (game of the year edition)")

white = (255,255,255)
gameDisplay.fill(white)
kratos(0,0)

count = 0
while True:
    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            pygame.quit()
            quit()
    if count <= 500:
        blood(randint(0,800),randint(0,600))
        rectCount= rectCount+1
        
    pygame.display.update()
```