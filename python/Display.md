# A virtual Display in Python
The display class is the main class to manipulate the LED matrix. It holds a second buffer locally on the raspberry (or whereever the python code runs) and offers methods to manipulate the pixels in the buffer. The class is also responsible for transmission of the pxel data to the matrix. Therefore the constructor needs the name of the serial port asl well as the baudrate. The baudrate must match the value in the arduino sketch.

## Class Display API

### The constructor
 ```python
 def __init__(self, cols, rows, mode=MODE_LTR, portName='/dev/ttyACM0', baudrate=1000000, framerate=25) 
 ```