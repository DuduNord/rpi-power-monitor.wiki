Welcome to the rpi-power-monitor wiki!

See here the schematic that I have implemented. Do not trust the different resistor/cap values. These have to be updated.

I have also tried to implement some hardware trick to force the analog signals to GND when the current probe is not inserted. Depending on your current probe and its jack connector, you will have to mount some resistors and leave the other not mounted. The easiest would be with a 2 terminal jack connector, but most of the time the probe is shipped with a 3 contact connector, with the middle one not connected. 

## Some command to debug and use the system: ## 
to get access to the CLI of Influx : ``` docker exec -it influx /bin/bash ```