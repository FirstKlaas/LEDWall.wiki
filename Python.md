# The Idea
Because of the computational and memory limitations of the arduino platform, the more advanced stuff is don in the raspberry pi.

To use the LED matrix in a pythonic way, I wrote a class called [Display](python/Display), which offers all the convenience methods to handle pixel manipulation on the LED matrix.

To update the pixel data on the arduino, just call the update method. It pushes all bytes via serial communication to the arduino. It is important that the baudrate on both sides is the same. I successfully tested a baudrate of 1.000.000.

A simple python script would look like this:

 ```python
 from ledwall import Display

 d = Display(16,32, baudrate=1000000, port='/dev/ttyACM0')
 red = (255,0,0)
 d.setPixel(2,2,red)
 d.setPixel(7,9,red)
 d.update()
 ```