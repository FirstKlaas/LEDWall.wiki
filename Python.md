# The idea
Because of the computational and memory limitations of the arduino plattform, the more advanced stuff is don in the raspberry pi.

To use the LE matrix in a pythonic way, I wrote a class called Display, wich offers all the convenience methods to hanle pixel manipulation on the LED matrix.

To update the pixel data on the arduino, just call the update method. It pushes all bytes via serial communication to the arduino. It is important that the boudrate on both sides are the same. I successfully used a boudrate of 1.000.000.

A simple python script woul look like this:

 ```python
 from ledwall import Display

 d = Display(16,32, baudrate=1000000, port='/dev/ttyACM0')
 red = (255,0,0)
 d.setPixel(2,2,red)
 d.setPixel(7,9,red)
 d.update()
 ```