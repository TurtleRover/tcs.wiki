One of the main features of Turtle's electronics is wireless programming and debugging of embedded electronics - in our case STM32F030. But the presented steps can be easily adapted to any other microcontroller which supports SWD - Serial Wire Debug.

# But wait, wireless programming? You're joking...
Yeah, we were also surprised that there is **almost nothing** on the Internet how it can be achieved. And actually yes, we are joking, because the programming itself is not wireless. Microcontroller has to be connected to some device which will be used as programmer. But if we use it along with Raspberry Pi? And we all know that ssh connection with RPi is pretty easy. So, what do we need more? :smirk: 

## Sources
Here you can find all the sources which helped us while working on this feature:
+ https://visualgdb.com/tutorials/arm/st-link/
+ http://vedder.se/2012/12/debugging-the-stm32f4-using-openocd-gdb-and-eclipse/
+ https://stackoverflow.com/questions/5535110/stm32-gdb-openocd-commands-and-initialization-for-flash-and-ram-debugging
+ http://openocd.org/doc/html/index.html
+ https://learn.adafruit.com/programming-microcontrollers-using-openocd-on-raspberry-pi/wiring-and-test
+ https://learn.adafruit.com/programming-microcontrollers-using-openocd-on-raspberry-pi/compiling-openocd

Where the last page was the most vital for us. It describes exactly the same what we wanted to achieve, but with Arduino instead of STM32 microcontroller.

# Let's start with electronics
First thing to do is to download the datasheet of your microcontroller and find which pins are enabled as SWD:

<p align="center">
<img align="center" src=http://turtlerover.com/open-source-img/img/SWD-STM32.png width="512">
</p>

Now, take a closer look at the RPi pinout presented on the [adafruit](https://learn.adafruit.com/programming-microcontrollers-using-openocd-on-raspberry-pi/wiring-and-test):

<p align="center">
<img align="center" src=https://cdn-learn.adafruit.com/assets/assets/000/031/318/medium800/raspberry_pi_SWDPinoutPi2.png width="512">
</p>

Note the **difference in pin numbering**! On the adafruit website authors use the numbers directly from the processor, not the header numbers as most of us used to.

<p align="center">
<a href="http://turtlerover.com/open-source-img/img/SWD-STM-RPi-connection2.png" target="_blank"><img align="center" src=http://turtlerover.com/open-source-img/img/SWD-STM-RPi-connection2.png></a>
</p>

Make sure you make the wiring correctly in your project!

# OpenOCD

> The Open On-Chip Debugger (OpenOCD) aims to provide debugging, in-system programming and boundary-scan testing for embedded target devices.

[OpenOCD Project Website](http://www.openocd.net)

We use OpenOCD defined rules to enable STM32 programming directly from Raspberry Pi microprocessor.

## Install OpenOCD on Raspberry Pi
Unfortunately OpenOCD isn't available from the repositories and we need to compile it from scratch. From the other side though, [here](https://learn.adafruit.com/programming-microcontrollers-using-openocd-on-raspberry-pi/compiling-openocd) you can find excellent tutorial how to do it :smirk:

## Find interface and target

**Interface** describes our *programmer* - in our case Raspberry Pi. Let's type in Raspberry's console:
```bash
ls /usr/local/share/openocd/scripts/interface/
```
Now you should see the supported devices. We are interested in ```raspberrypi2-native.cfg```. Write down the name of the file (ok, you can always copy it later from here :wink:)

Note: don't bother if you have Raspberry Pi 3. In RPi 2 and RPi 3 the interfaces are exactly the same, so this file will work for both of them.

**Target** describes a microcontroller which we want to program. Let's see the supported ones:
```bash
ls /usr/local/share/openocd/scripts/target/
```
Impressive list, right? Find your microcontroller there and write down the filename. In our case ```stm32f0x.cfg```.

## Prepare OpenOCD configuration file

Now it's time to write configuration file for our microcontroller. As a good starting point we took the one from [adafruit](https://learn.adafruit.com/programming-microcontrollers-using-openocd-on-raspberry-pi/wiring-and-test):

```bash
source [find interface/raspberrypi2-native.cfg]
transport select swd
 
set CHIPNAME at91samd21g18
source [find target/at91samdXX.cfg]
 
# did not yet manage to make a working setup using srst
#reset_config srst_only
reset_config  srst_nogate
 
adapter_nsrst_delay 100
adapter_nsrst_assert_width 100
 
init
targets
reset halt
```

In case of STM family we don't have to provide ```CHIPNAME```, instead it's crucial to set ```WORKAREASIZE``` to ```0x2000```. The modified file looks as follows:

```bash
source [find interface/raspberrypi2-native.cfg]
transport select swd

set WORKAREASIZE 0x2000
source [find target/stm32f0x.cfg]

reset_config srst_only srst_nogate
adapter_nsrst_delay 100
adapter_nsrst_assert_width 100

init
targets
reset halt
```

Find some cosy place on your SD card, create a file named ```openocd.cfg``` and paste there the above code.

## Verify electronics
To verify whether everything works smooth and nice, go to the directory where you placed ```openocd.cfg``` file and type:
```bash
sudo openocd
```
Now, you should see something similar:

<p align="center">
<img align="center" src=http://turtlerover.com/open-source-img/img/turtle-openocd.png>
</p>

# Eclipse
It's possible, but it's difficult, to flash and debug software directly from the shell. That's why it would be nice to configure Eclipse to be compatible with OpenOCD programming and debugging.

## Ensure GDB is able to establish connection with OpenOCD
First of all we need to be sure that nothing blocks connection.
+ On **Raspberry Pi** execute ```sudo openocd```
+ On **local computer** launch arm-gdb by executing ```arm-none-eabi-gdb``` and then ```target remote 192.168.2.109:3333``` where ```192.168.2.109``` is the IP address of Raspberry Pi

If everything is fine, you should see:
+ On **local computer**
<p align="center">
<img align="center" src=http://turtlerover.com/open-source-img/img/gdb-local-computer.png>
</p>

+ On **Raspberry Pi**
<p align="center">
<img align="center" src=http://turtlerover.com/open-source-img/img/gdb-rpi.png>
</p>

The last test is to establish telnet connection from local computer and Raspberry Pi. Leave the openocd running on RPi and on local computer execute: ```telnet 192.168.2.109 4444```. Remember to change the IP! You should get the connection now. Type ```exit``` to quit.

## Install OpenOCD Eclipse plugin

To use OpenOCD remotely you need to install the *GNU ARM C/C++ OpenOCD Debugging* plugin. [Here](https://gnu-mcu-eclipse.github.io/debug/install/) you'll find a great tutorial how to do it.

## Set Rut Configurations
To use wireless programming and debugging in an existing project you have change Run Configurations.
+ Open your project in eclipse and select **Run** -> **Run Configurations...**
+ In the new window right-click on the **GDB OpenOCD Debugging** and choose **New**
<p align="center">
<img align="center" src=http://turtlerover.com/open-source-img/img/eclipse-openocd-1.png>
</p>

+ Give a good name to the configuration and change the settings in **Debugger** tab:
<p align="center">
<img align="center" src=http://turtlerover.com/open-source-img/img/eclipse-openocd-2.png>
</p>

+ Repeat the above step (with the same configuration) for **Debug Configurations** -> **GDB OpenOCD Debugging**
+ In the same window add the *GDB Hardware Debugging Configuration* with following settings:
<p align="center">
<img align="center" src=http://turtlerover.com/open-source-img/img/eclipse-openocd-4.png>
</p>

# Test it!
Write some mind blowing software, run ```sudo openocd``` on Raspberry and run it!
<p align="center">
<img align="center" src=http://turtlerover.com/open-source-img/img/eclipse-openocd-5.png>
</p>

You should be able trace the program and all the registers values in real-time :wink: Have fun!

<p align="center">
<img align="center" src=http://turtlerover.com/open-source-img/img/eclipse-openocd-3.png>
</p>