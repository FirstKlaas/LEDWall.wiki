# The Idea
Because of the computational and memory limitations of the arduino platform, the more advanced stuff is don in the raspberry pi.

To use the LED matrix in a pythonic way, I wrote a class called [Display](python/Display.md), which offers all the convenience methods to handle pixel manipulation on the LED matrix.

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

## Framerates
For animations or some game we need a framerate of at least 15 frames/second. The higher, the better. But all the computation ans transferring has to be done within the time for one frame. If you want to achieve a framerate of 25 FPS, then alll the magic has to happen within 1.000 / 25 = 40 ms. Due to the nature of the LED stripes this can become quite a challenge.

Updating the LED panel consists of three parts: 

1. Part One: Doing whatever needs to be done on the arduino to update the pixels in an Display instance.
2. Part Two: Pushing the data from the raspberry pi to the arduino.
3. Part Three: Updating the LED stripe.


