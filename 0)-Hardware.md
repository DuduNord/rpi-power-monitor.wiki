See below the schematic that I have implemented, and the layout. 
The EasyEDA files (layout and schematic) and the corresponding PDF are located here : [https://github.com/DuduNord/rpi-power-monitor/blob/master/docs/Layout%20pack.zip](Layout pack.zip)

In this hardware, I have implemented a LDO to generate a 4,2V. Why 4,2V ? Good questions... In fact the ADC does have a lower sampling rate at 3,3V than at 5V. The sampling rate is the number of measurement per second that you can have. The highest, the best of course.
To try to increase the sampling rate, we have to increase the power supply of the ADC. But we have to take care about the digital interface, because the ADC with a 5V power, will wait and generate 5V signals. This is really dangerous for the PI that can only support a 3.3V signal. Also the ADC can only understand a voltage above 0.7V as a '1'. This is why we have then a voltage of 4,2V. You can see then :
1) a voltage divider on the MISO to translate a 5V to 3,3V
2) a LDO to generate 4.2V that is below 3,3V/70% (becasue 3,3V is the signal that we will have from the PI and that the ADC needs to detect)
3) a jumper to select if you want to try this or not.

Honestly I did not try and kept 3.3V.

I have also tried to implement some hardware trick to force the analog signals to GND when the current probe is not inserted. Depending on your current probe and its jack connector, you will have to mount some resistors and leave the other not mounted. The easiest would be with a 2 terminal jack connector, but most of the time the probe is shipped with a 3 contact connector, with the middle one not connected. 
1. For a classic connection, just mount Rx00 (R100/R200~R600) and adjust it to the current transformer.
2. Some current transformer does already have the resistor inside. Be careful about this. In that case, no need for this resistor

If you have a 2 terminal jack connector with no internal resistor, you can try to replace R100 by R101 (R100 not mounted) // mount R102 with a high value like 100K // keep R103 not mounted. 

The result will be that :

When the CT is connected, the ring 1 will be connected to pin 3 through the CT's jack plug. This does connect the sense resistor to BIAS_V, for the measurement. Also pin 2 and pin 10 is disconnected, that disconnect also R102.
When the CT is not connected, the ring 1 and pin 3 are not connected, but pin 10 and pin 2 are connected. The result is quite simple : the input of the ADC is connected to GND through R102. The RPI can then detect that the CT is not connected and avoid to measure this channel. But also the VREF is not tied to GND and then does not waste some current by sourcing it through R101+R102.

**Please note that this trick will be only valid if the python program does handle this.**

![](https://github.com/DuduNord/rpi-power-monitor/blob/master/docs/jack_connect.png)

I also think that it would be easier to have a VREF at VIN/2. Some parts do exist with the internal resistor divider. The package would be then easier to mount. But you would be limited in the part selection. 

![](https://github.com/DuduNord/rpi-power-monitor/blob/master/docs/Schematic.png)

![](https://github.com/DuduNord/rpi-power-monitor/blob/master/docs/LayoutGlobal.png)

