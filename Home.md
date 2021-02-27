Welcome to the rpi-power-monitor wiki!

See here the schematic that I have implemented. Do not trust the different resistor/cap values. These have to be updated.

I have also tried to implement some hardware trick to force the analog signals to GND when the current probe is not inserted. Depending on your current probe and its jack connector, you will have to mount some resistors and leave the other not mounted. The easiest would be with a 2 terminal jack connector, but most of the time the probe is shipped with a 3 contact connector, with the middle one not connected. 

## Some command to debug and use the system: ## 
You can run first ``` docker ps ``` to have the name of influx in docker. I think the important name is the one in the "NAMES" column. In my case "influx"

To get access to the CLI of Influx : ``` docker exec -it influx /bin/bash ``` you can quit with ``` exit ```

You can also run some queries like Grafana does with : ``` curl -G -i http://localhost:8086/query?db=power_monitor --data-urlencode "q=SELECT integral("power") /3600000 FROM "raw_cts" WHERE ("ct" = '0') AND time >= now() - 12h" ``` but the result not not easy at all to read because the result is not formated in a nice table to read. You can only copy/paste in Excel and then format as you need.

Once you are in the CLI, you can first check if you can find the database with ``` influx -execute 'SHOW DATABASES' ```  > it should list your databases, including "power_monitor". Then to query Influx, try this : ``` influx -database 'power_monitor' -execute 'SELECT last("voltage") FROM "voltages"' -format 'json' -pretty ``` or ``` influx -database 'power_monitor' -execute 'SELECT last("voltage") FROM "voltages"' ``` 

You can type ``` influx --help ``` to get the possible commands. you can see that you can change the result format by addin/changing ``` -format 'json' ``` or ``` -format 'csv' ``` (column is the default one, so adding this or use no format would give the same thing)