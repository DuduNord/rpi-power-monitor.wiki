Welcome to the rpi-power-monitor wiki!

See here the schematic that I have implemented. Do not trust the different resistor/cap values. These have to be updated.

I have also tried to implement some hardware trick to force the analog signals to GND when the current probe is not inserted. Depending on your current probe and its jack connector, you will have to mount some resistors and leave the other not mounted. The easiest would be with a 2 terminal jack connector, but most of the time the probe is shipped with a 3 contact connector, with the middle one not connected. 

## Some command to debug and use the system: ## 
My target is to use in Grafana some queries to get a cost of use with specific time range, becasue you may have different energy prices during the day (price may be different during the night than during normal day). So we have to find the right queries to implement them Grafana. But Grafana is not ideal to try and find the right sentence. And if it does not work, you amy have some difficulties to understand why. So let's start with Influx directly and then, when it will work, let see how to implement in Grafana.
> Note : you have in Grafana a button called "Query inspector". You can see the exact query that is send to Influx and the result from Influx. If Influx report a table, you can also see some details. But the formating is not easy to read.

You can run first ``` docker ps ``` to have the name of influx in docker. I think the important name is the one in the "NAMES" column. In my case "influx"

To get access to the CLI of Influx : ``` docker exec -it influx /bin/bash ``` you can quit with ``` exit ```

You can also run some queries like Grafana does with : ``` curl -G -i http://localhost:8086/query?db=power_monitor --data-urlencode "q=SELECT integral("power") /3600000 FROM "raw_cts" WHERE ("ct" = '0') AND time >= now() - 12h" ``` but the result not not easy at all to read because the result is not formated in a nice table to read. You can only copy/paste in Excel and then format as you need.

Once you are in the CLI, you can first check if you can find the database with ``` influx -execute 'SHOW DATABASES' ```  > it should list your databases, including "power_monitor". Then to query Influx, try this : ``` influx -database 'power_monitor' -execute 'SELECT last("voltage") FROM "voltages"' -format 'json' -pretty ``` or ``` influx -database 'power_monitor' -execute 'SELECT last("voltage") FROM "voltages"' ``` 

You can type ``` influx --help ``` to get the possible commands. you can see that you can change the result format by addin/changing ``` -format 'json' ``` or ``` -format 'csv' ``` (column is the default one, so adding this or use no format would give the same thing)

### Deep in the query detail ### 
I found this website explaining how to create a time range in Influx with a query in a query : https://stackoverflow.com/questions/42819058/query-influxdb-for-specific-hours-every-day : 

"You can formulate an aggregation/selection of what you want to see in that given hour so that you end up with having one value per hour. For example, (mean/max/count number of checkin-checkouts in that hour for a given person, which may be what you are looking for, or that you may use to identify the days that you would like to them individually query to see what happened there).

For example, I want to obtain the measurement of electricity consumption daily from 00:00 to 06:00 a.m. I make a first subquery that divides the measurements grouping by 6 hours starting at 00:00 of a given date. Then in the main query, I group by 24 hours and I select the first value (first query). 

If you want 2-4 pm, so 14:00-16:00, you need to first group by 2 hours in the subquery, then offseting the set by 14h so that it starts at 14:00.. (second query)" 

```
SELECT first("mean") FROM (SELECT mean("value") FROM "Energy" WHERE "devicename" = 'Electricity' AND "deviceid" = '0_5'  AND time > 
        '2017-01-01' GROUP BY time(6h) )           WHERE time > '2017-01-01'           GROUP BY time(24h)
SELECT first("mean") FROM (SELECT mean("value") FROM "Energy" WHERE "devicename" = 'Electricity' AND "deviceid" = '0_5'  AND time >
        '2017-01-01T14:00:00Z' GROUP BY time(2h) ) WHERE time > '2017-01-01T14:00:00Z' GROUP BY time(24h,14h)
```
Let's try to understand a bit. Everything seems to be around time and how we can group this time. Seems logic, isn't it ? 

Let's also remind what I want to do : my energy does cost more between 7AM and 11PM. But there are 2 other power ranges : super cheap from 2 to 6AM and cheap only from 11PM to 2AM and from 6AM to 7AM. So i need to sum the energy in these ranges, everyday.

From the query/webpage above and Influx help (https://docs.influxdata.com/influxdb/v1.7/query_language/data_exploration/#group-by-time-intervals-and-fill), the process would be : 
1a) Create one query that will add for a fixe time range, starting when we want 
1b) Create the top query that will select the first value of the range every day (this is then important to start the previous query at the right timing)
2) Make 4 queries to select each period : 15h from 7AM + 3h from 11PM + 4h from 3AM + 1h from 6AM
3) Multiply each of them by the corresponding energy price
4) create variables in Grafana and use the time filter that is automatically generated by Grafana

select sum("integral") from (SELECT integral("power") /3600000 FROM "raw_cts" WHERE ("ct" = '0') AND $timeFilter GROUP BY time(1h))
Chiffres : 
1) SELECT integral("power") /3600000 FROM "raw_cts" WHERE ("ct" = '0') AND $timeFilter
2) select sum("integral") from (SELECT integral("power") /3600000 FROM "raw_cts" WHERE ("ct" = '0') AND $timeFilter GROUP BY time(1h))
3) select sum("integral") from (SELECT integral("power") /3600000 FROM "raw_cts" WHERE ("ct" = '0') AND $timeFilter GROUP BY time(1h,7h)) > fonctionne pas le group 7h

Graph qui donnent la meme chose
1) SELECT integral("power") /3600000 FROM "raw_cts" WHERE ("ct" = '0') AND $timeFilter GROUP BY time(1h)
2) SELECT integral("power") /3600000 FROM (SELECT "power" FROM "raw_cts" WHERE "ct" = '0' and time > '2021-01-01T07:00:00Z') WHERE $timeFilter GROUP BY time(1h)

