To enable i2c bus on Raspberry Pi flashed with Buildroot Linux image, first of all, follow the steps mentioned [here.](https://github.com/cu-ecen-5013/buildroot-assignments-base/wiki/Raspberry-Pi-Hardware-Hints) After that find following steps for troubleshooting i2c.

* First, confirm the i2c_dev module running on Raspberry Pi using **$lsmod** command. 

  ![lsmod command](https://github.com/cu-ecen-5013/final-project-modi-disha/blob/main/lsmod_wiki.jpg)
* Second, figure out which i2c bus device number using **$ls** command from /dev folder. Depending on which i2c bus you are using the devices will show i2c-x drivers. Here x can be 0, 1, or 2. 

  ![ls /dev command](https://github.com/cu-ecen-5013/final-project-modi-disha/blob/main/ls_dev_wiki.jpg)
* Third, use $i2cdetect command. To use the i2cdetect command we should have installed i2ctools from Buildroot make menuconfig option. **i2cdetect** will display a grid of numbers with the addresses of any I²C devices shown within the grid. Depending on your i2c bus number give command **$i2cdetect -y x**. This should show an i2c device connected to the Raspberry Pi. As an example, the following picture shows one i2c device connected.

  ![i2cdetect -y x command.](https://github.com/cu-ecen-5013/final-project-modi-disha/blob/main/i2cdetect_wiki.jpg)
* In case if i2cdetect for all the i2c bus present on Raspberry Pi does not show any hardware connected, then you can assume there should be one of the two issues. Either you have the wrong hardware connections or it's the issue from the i2c firmware side. I2C device works majorly with 4 hardware pin connections: VCC, GND, SDA, SCL. However, depending on an i2c device you may need a few more connections, check your device datasheet carefully. Check these pins of your i2c device connections against your Raspberry Pi model pin diagram. To segregate whether it is Raspberry Pi and I2C sensor connection or it is the firmware issue, you can flash a full-fledge Raspbian Linux image (e.g; https://downloads.raspberrypi.org/raspbian/images/raspbian-2017-07-05/) on your Raspberry Pi. Enable the i2c interface and run the i2cdetect command. If this shows the device connected, then now this makes it clear that there is some issue with the firmware. 

* In case you have proper hardware connections and you also have i2c drivers running on Raspberry Pi. However, if your i2cdetect command does not show any device connected as shown in the picture, it is most likely that your sensor and Raspberry Pi i2c bus have a baud rate mismatch. 

  ![](https://github.com/cu-ecen-5013/final-project-modi-disha/blob/main/i2cdetectblack_wiki.jpg)
* There are two ways we can change the i2c bus baud rate in build root. The I²C bus supports several bus speeds, typically 100KHz, 400KHz, 1MHz, 3.4MHz, and 5.0MHz. Depending on the model of the Raspberry Pi, it has a corresponding maximum speed it can support. Another point to note is if you have a sensor with a clock stretching enabled, you need to slow down the rate of an i2c bus. In this scenario, we can set the i2c baud rate as 9600 or 10000.
* We can set the bus speed by editing "rpi-firmware/config.txt". Change the file at /output/images/rpi-firmware/config.txt to include **dtparam=i2c_arm=on, dtparam=i2c_baudrate=xxxxxxx** (Here, xxxxxxx can be 10000 or any other supported baudrate) as shown below.

  ![](https://github.com/cu-ecen-5013/final-project-modi-disha/blob/main/configtxt_wiki.jpg)

* Alternatively, a clock speed of an i2c bus can be updated via **make linux-menuconfig** steps as well. From Buildroot folder, we can give the command make linux-menuconfig, and then from "Device Drivers -> I2C support -> I2C Hardware Bus support -> BCM2708 I2C baudrate" section, we can update the baud rate of the i2c bus. 

** References I have followed for this content are as follows.
1. https://www.abelectronics.co.uk/kb/article/1/i2c-part-2---enabling-i-c-on-the-raspberry-pi
2. https://stackoverflow.com/questions/30325351/ioerror-errno-5-input-output-error-while-using-smbus-for-analog-reading-thr
3. https://stackoverflow.com/questions/62757687/raspberry-pi-4-i2c-bus-not-working-correctly