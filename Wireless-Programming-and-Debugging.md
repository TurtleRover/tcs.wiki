One of the main features of Turtle's electronics is wireless programming and debugging of embedded electronics - in our case STM32F030. But the presented steps can be easily adapted to any other microcontroller which supports SWD - Serial Wire Debug.

# But wait, wireless programming? You're joking...
Yeah, we were also surprised that there is **almost nothing** on the Internet how it can be achieved. And actually yes, we are joking, because the programming itself is not wireless. Microcontroller has to be connected to some device which will be used as programmer. But if we use it along with Raspberry Pi? And we all know that ssh connection with RPi is pretty easy. So, what do we need more?

## Sources
Here you can find all the sources which helped us while working on this feature:
+ https://visualgdb.com/tutorials/arm/st-link/
+ http://vedder.se/2012/12/debugging-the-stm32f4-using-openocd-gdb-and-eclipse/
+ https://stackoverflow.com/questions/5535110/stm32-gdb-openocd-commands-and-initialization-for-flash-and-ram-debugging
+ http://openocd.org/doc/html/index.html

# Let's start with electronics
First thing to do is to download the datasheet of your microcontroller and find which pins are enabled as SWD:
![](http://turtlerover.com/open-source/img/SWD-STM32.png)
