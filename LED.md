## :file_folder: Folder(s): GPIO
## :page_facing_up: File(s): [blink.py](https://github.com/AhmedAl-Doori/Engineering4_Notebook/blob/master/GPIO/blink.py), and ...
Libraries are important for PIs to communicate with certain hardware parts like Accelerometers. In this program, lights don't need special libraries but they still need the PI to import GPIO to communicate with the pins. 
```python
import RPi.GPIO as GPIO
```
### Blinking LEDs
This program needs a loop of delays to give the blinking effect. In python, the delay function is sleep() and it needs a library too.
```python
import time
time.sleep(1) #one second delay
```
After importing the GPIO library, it's important to set the pins using setmode() and specify the output using setup().
GPIO.setmode(GPIO.BOARD) numbers the pins | GPIO.setmode(GPIO.BCM)  numbers according to what's written on the PI. It's a personal preference. 
```python 
LED = 11
GPIO.setmode(GPIO.BOARD) 
GPIO.setup(LED,GPIO.OUT)
```
finally add the while loop and the program is complete!
```python 
#blink.py
import RPi.GPIO as GPIO
import time
GPIO.setwarnings(False)
LED = 11
i = 0
GPIO.setmode(GPIO.BOARD)
GPIO.setup(LED,GPIO.OUT)
while i<10:
	GPIO.output(LED,GPIO.HIGH)
	time.sleep(1)
	GPIO.output(LED,GPIO.LOW)
	time.sleep(1)
	i = i+1
GPIO.output(LED,GPIO.LOW)
```

