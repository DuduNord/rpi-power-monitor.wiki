# How to use Influx without Grafana ? See below.

You can run first ``` docker ps ``` to have the name of influx in docker. I think the important name is the one in the "NAMES" column. In my case "influx". This name will be used to call the CLI and get something more friendly.

You can already run some queries (like Grafana does) with : ``` curl -G -i http://localhost:8086/query?db=power_monitor --data-urlencode "q=SELECT integral("power") /3600000 FROM "raw_cts" WHERE ("ct" = '0') AND time >= now() - 12h" ``` . 

If you are not familiar with the query and the possible request, you can check in Grafana how the query is formated for InfluxDB. You can see with the QueryInspector tool in Grafana how the time range is applied. You can then copy the query and adapt it.

But the result not not easy at all to read because the result is not formated in a nice table to read. You can only copy/paste in Excel and then format as you need.

You can also "enter" in the CLI to get a much friendly interface. To get access to the CLI of Influx : ``` docker exec -it influx /bin/bash ``` you can quit with ``` exit ```

Once you are in the CLI, you can first check if you can find the database with ``` influx -execute 'SHOW DATABASES' ```  > it should list your databases, including "power_monitor". Then to query Influx, try this : ``` influx -database 'power_monitor' -execute 'SELECT last("voltage") FROM "voltages"' -format 'json' -pretty ``` or ``` influx -database 'power_monitor' -execute 'SELECT last("voltage") FROM "voltages"' ``` 

You can type ``` influx --help ``` to get the possible commands. you can see that you can change the result format by addin/changing ``` -format 'json' ``` or ``` -format 'csv' ``` (column is the default one, so adding this or use no format would give the same thing)

Up to you then to try different queries. I rather use Grafana and the QueryInspector button > you can see the query ($time is then "clear") but also see the error message, the database result/table in a clean format.