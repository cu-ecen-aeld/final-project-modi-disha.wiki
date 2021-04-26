# Overview
This page provides an overview of Disha's contribution to the AESD Final Project

# Video Outline
Find the AESD Final Project Demo video [here.](https://github.com/cu-ecen-5013/final-project-modi-disha/blob/main/Disha_AESD_Demo.mp4)

The video demonstrates:

* Setup of Buildroot on Raspberry Pi 3B
* Socket Communication between Socket Client and two Socket Servers
* Socket Client Source code setup
* Mutex protection for thread shared memory
* Inter-process communication for process shared memory
## Challenges
My most difficult challenge when implementing this project were:

* Connecting Apple/Microsoft keyboard with Raspberry Pi 3B.
* i2cdetect failed to detect i2c device connected with Raspberry Pi 3B.
* **-lrt** and **-lpthread** failing on Buildroot package make files.
* **-wiringPi** flag failing on Buildroot package make files as it has dependencies on enable c++ api in make menuconfig.
* Figuring out the time delay for LCD clear screen command.  
## Lessons Learned
The most important topics I learned from this project were:

* With the i2cdetect command not showing an i2c device connected to the i2c bus issue, I learned how to change i2c bus baud rates and how clock stretching impacts baud rate on Buildroot Raspberry Pi.
* Working with Buildroot, I learned that if we change anything in make menuconfig toolchain, to see the changes applied we need to perform make clean and make again. However, turning on the compiler caching helps in these scenarios. 
* For any task, it is always better to develop and check code in smaller units before moving towards integrated modules. 
* Writing the code with all the error message printing with the corresponding error numbers saves troubleshooting time.
* It is always a good idea to separate out hardware connection issues from the software units. To segregate these two issues during my final project implementation I did use a full-fledge Raspbian Linux image to first check my hardware connections.
* I also learned that looking carefully at Buildroot builds messages is helpful. Specifically when the Buildroot package makefiles are getting executed. Looking at your compilation flags are properly applied or not really helps. 
