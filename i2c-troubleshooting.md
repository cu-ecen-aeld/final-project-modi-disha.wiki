First to enable i2c bus on Raspberry Pi flashed with Buildroot Linux image follow the steps mentioned [here.](https://github.com/cu-ecen-5013/buildroot-assignments-base/wiki/Raspberry-Pi-Hardware-Hints)

* First, confirm the i2c-dev module running on Raspberry Pi using **$lsmod** command.
* Second, figure out which i2c bus device number using **$ls** command from /dev folder. Depending on which i2c bus you are using the devices will show i2c-x drivers. Here x can be 0, 1, or 2. 
* Third, use $i2cdetect command. To use the i2cdetect command we should have installed i2ctools from buildroot make menuconfig option. Depending on your i2c bus number give command **$i2cdetect -y x**. This should show i2c device to the Raspberry Pi.
![i2cdetect -y x command.](file:///C:/Users/disha/OneDrive/Desktop/AESD_PROJECT/i2cdetectwiki1.jpeg)