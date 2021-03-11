# How to use Influx without Grafana ? See below.

You can run first ``` docker ps ``` to have the name of influx in docker. I think the important name is the one in the "NAMES" column. In my case "influx"

To get access to the CLI of Influx : ``` docker exec -it influx /bin/bash ``` you can quit with ``` exit ```

You can also run some queries like Grafana does with : ``` curl -G -i http://localhost:8086/query?db=power_monitor --data-urlencode "q=SELECT integral("power") /3600000 FROM "raw_cts" WHERE ("ct" = '0') AND time >= now() - 12h" ``` but the result not not easy at all to read because the result is not formated in a nice table to read. You can only copy/paste in Excel and then format as you need.

Once you are in the CLI, you can first check if you can find the database with ``` influx -execute 'SHOW DATABASES' ```  > it should list your databases, including "power_monitor". Then to query Influx, try this : ``` influx -database 'power_monitor' -execute 'SELECT last("voltage") FROM "voltages"' -format 'json' -pretty ``` or ``` influx -database 'power_monitor' -execute 'SELECT last("voltage") FROM "voltages"' ``` 

You can type ``` influx --help ``` to get the possible commands. you can see that you can change the result format by addin/changing ``` -format 'json' ``` or ``` -format 'csv' ``` (column is the default one, so adding this or use no format would give the same thing)
