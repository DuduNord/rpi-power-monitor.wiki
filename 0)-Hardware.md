See below the schematic that I have implemented, and the layout :
![](https://github.com/DuduNord/rpi-power-monitor/blob/master/docs/Schematic.png)

I have also tried to implement some hardware trick to force the analog signals to GND when the current probe is not inserted. Depending on your current probe and its jack connector, you will have to mount some resistors and leave the other not mounted. The easiest would be with a 2 terminal jack connector, but most of the time the probe is shipped with a 3 contact connector, with the middle one not connected. 

I also think that it would be easier to have a VREF at VIN/2. Some parts do exist with the internal resistor divider. The package would be then easier to mount. But you would be limited in the part selection. 

In this hardware, I have implemented a LDO to generate a 4,2V. Why 4,2V ? Good questions... 