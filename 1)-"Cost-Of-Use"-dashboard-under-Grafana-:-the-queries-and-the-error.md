## WHAT I WANT TO DO :
My target is to use in Grafana some queries to get a cost of use with specific time range, because you may have different energy prices during the day or night or during the WeekEnd. So we have to find the right queries to implement in Grafana. 

If you think that Grafana is not ideal to try and find the right query, or if it does not work or if you have some difficulties to understand why, you can try to get access to Influx directly (under Putty or equivalent terminal). Then, when it will work, you can implement the right queries in Grafana.
But you have in Grafana a button called "Query inspector". You can see the exact query that is send to Influx and the result from Influx, in a nice formating. You can also download the data/table under CSV/XLS format to make your own verification. That's what I used. if you want to try under Putty, let's see the specific page in my Wiki.

### Cost of Use to implement
The idea is to implement these different ranges : 
1. low cost between 11PM and 2AM and from 6AM to 7AM
2. super low cost between 2AM and 6AM
3. normal cost between 7AM and 23PM

![](https://github.com/DuduNord/rpi-power-monitor/blob/master/docs/PlageHoraire.png)

I need then to find a way to run queries for each range, add the low cost ranges and apply a price.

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

### 1) Explanation

Let's remind what I want to do : my energy does cost more between 7AM and 11PM. But there are 2 other power ranges : super cheap from 2 to 6AM and cheap only from 11PM to 2AM and from 6AM to 7AM. So I need to sum the energy in these ranges, everyday. I have in my loads a boiler that works only from 2AM. So this will really easy to make some measurements on this : all power range should be at 0, but the 2 to 6AM should have 100% of the power. 

From the query/webpage above and Influx help (https://docs.influxdata.com/influxdb/v1.7/query_language/data_exploration/#group-by-time-intervals-and-fill), the process would be for each period :
* calculate the consumed energy by period of _x_h (depending on the time range yuo calculate)
* delay the start of the _x_h integration (watt * hour / 1000 = kWh) to be aligned with the time range starting hour
> we will have then plenty of values, one every _x_h, starting at the beggining of our time range
* then select the first value every day, because we only care about the first time period.

A graph for the first range, starting at 2AM and for a duration of 4h : 
![](https://github.com/DuduNord/rpi-power-monitor/blob/master/docs/TimeRangeExplanation.png)

**VERY IMPORTANT :** you have to select a period range that can be repeated N time in a day. It does work with 1/2/3/4/6/8/12, but not with time range values. If your time range is specific, you will have to make different queries and then add them. 
> Example : one day can be divided in 4 ranges of 6h (4*6h=24h). But 24h cannot be equaly divided by 10h. If you start Monday at 00:00, you will have a group for 0:00-10:00 then 10:00-20:00. and then 20:00 to .. 6:00 the next day. And thne 6:00 to 16:00, etc etc. You time range is Ok the first day but then not anymore aligned the other days. Remember that you need the first falue of each day !!

For the long "normal price" range, we have then to make 2 different queries, because a single time range of 16h would not work.

![](https://github.com/DuduNord/rpi-power-monitor/blob/master/docs/TimeRangeExplanation-8hrange.png)

For the real queries, I will focus on the graph, I will explain why in the next wiki page. So you can create a graph with these queries. Let's continue. And first let's see what our boiler has used in the last 2 days per 30m range (not 1h) (the lines do show the different cost ranges) :
![](https://github.com/DuduNord/rpi-power-monitor/blob/master/docs/BoilerDetail.png)

### 2) Create one query that will calculate the energy per hour

I decided to use Wh instead of kWh, if you want kWh, you need to divide by 3600000 instead of 3600 :

```
SELECT integral("power") /3600 FROM "raw_cts" WHERE ("ct" = '2') AND $timeFilter GROUP BY time($Range1Duration,-$DayLightSaving+$Range1Hour)
```
where 
* $timeFilter is the time range selected in Grafana
* $Range1Duration (4h) is the duration of my first range
* $Range1Hour (2h) is the starting hour of this range
* $DayLightSaving is my UTC difference (Paris then 1h). I had to add this delay because my database does store the data with the local time. I need to change this paramerer 2 times per year, to adjust with the day light saving time. 

All these values are entered in the dahsboard as "constant" variables (dashboard setting > variables, plse read this : https://community.grafana.com/t/variable-constants-are-unreliable/15156).

**What does it do ?** It report a table of energy value, each value reprents one time range ("Range1Duration" = 4h). BUT the first value is delayed by "-$DayLightSaving+$Range1Hour" here 2h - 1h. 

Note that David recommend to use the universal time to store the data. Then Grafana can deal automatially with the local time. I did not do this and need to update my RPI time. But this will have an impact on the measurement. I need to make this one day.... Also in Grafana, I use the browser time. Honestly I am not sure if this would work with this "Cost Of Use" dashboard. If someone can try...

The result for the boiler : you can see 6 green dots per day, because there is 6 periods of 4h in a day (6*4h=24h) :

![](https://github.com/DuduNord/rpi-power-monitor/blob/master/docs/BoilerFirstQuery.png)

### 3) Then we just have to select the first value every day :  
```
select first("integral") from (
SELECT integral("power") /3600 FROM "raw_cts" WHERE ("ct" = '2') AND $timeFilter GROUP BY time($Range1Duration,-$DayLightSaving+$Range1Hour)
) WHERE time > ('2021-01-01T00:00:00Z' -$DayLightSaving+$Range1Hour) GROUP BY time(24h,-$DayLightSaving+$Range1Hour)
```
where 
* first("integral") is the fist value of a table, instead of "mean" or "total"
* I select "integral" becasue my previous query does return some "integral" calculations
* "GROUP BY time(24h", does give me only one falue per day, everyday. It will group only one value, the first one of the day.
* "-$DayLightSaving+$Range1Hour" is the same delay than in the previous query (we need to be aligned)
I am not sure if the time parameter "time > ('2021-01-01T00:00:00Z' -$DayLightSaving+$Range1Hour)" can be changed. I tried to swap the time conditions but it reported no data....

With our boiler, you can see that we have then only one dot per day that is the first value of one 24h (GROUP BY 24h). The others have disaperaed.

![](https://github.com/DuduNord/rpi-power-monitor/blob/master/docs/BoilerFullQuery.png)

### 4) Create all queries, one per period. 

In my case, I will need 4 periods : 

- 11PM to 2AM > period of 3h

- 2AM to 6AM > period of 4h

- 6AM to 7AM > period of 1h

- 7AM to 11PM > period of 16h, splitted in 2 periods of 8h (starting at 7AM and 3PM) that I will add later through Grafana (see point 1)

The total result, one dot per day per time range. 

![](https://github.com/DuduNord/rpi-power-monitor/blob/master/docs/BoilerAllQueries.png)

### 5) Add all queries and apply a price on them.

You can still use variable for the prices. Grafana does require "." and not ",". I decided to avoid dot in Grafana. So i need to divide again by 10000 because my price is like "0.1234€ per kWh". I enter then 1234 as the price for one range.
```
select first("integral") from (
SELECT integral("power")  / 3600000 * $SuperCreuse /10000 FROM "raw_cts" WHERE  $timeFilter GROUP BY time($Range1Duration,-$DayLightSaving+$Range1Hour)
) WHERE time > ('2021-01-01T00:00:00Z' -$DayLightSaving+$Range1Hour) GROUP BY time(24h,-$DayLightSaving+$Range1Hour)
```
where "$SuperCreuse /10000" is the cost of one kWh.

Here you can see the graph (to see the different results per day), but also the final total value that will be implemented in Grafana 👍 

![](https://github.com/DuduNord/rpi-power-monitor/blob/master/docs/BoilerAllQueriesPrice.png)

### 6) Conclusion ? 

What would give these queries for a normal load ? See below for a heater, over 2 days. Is it accurate ? Maybe, I did not compute everything manualy to compare. But I know that I have an issue. Let's see with the boiler.
![](https://github.com/DuduNord/rpi-power-monitor/blob/master/docs/HeaterOverview.png)

With my boiler, I have sometime this (here for the energy requested for the 3rd of March) :
![](https://github.com/DuduNord/rpi-power-monitor/blob/master/docs/BoilerIssueTable2.png)

Where is the error ? We can see that the total energy for Pleine1 and Pleine2 are not equal to 0, when the graph does show only ~0Wh values. Why ? Let's see the raw data (table on the right) for "Pleine1". We see 2 lines that are not empty. The line for the 3rd of March is indeed at 0kWh and then plotted at 0. But the 2nd of March (day before that is not plotted) is equal to the total of the 3rd. I tried different date and this is always the same : the "gost" value (orange) is equal to the total value in "overview global" graph, circled in purple. Seems that Pleine1 and Pleine2 have the same issue, then report the same value. 

What I understand is that Grafana fill the left portion of the graph, even if it does not show the 2kW plot. This is maybe easier to explain like this :
* The blue star is the position of my mouse and Grafana does give me the data value for this hour
* The green plots is the energy per hour. The Orange (not really visible) is the energy for range 3, from 7AM and for a duration of 8h
* You can see that the orange serie does give one unique value a 7AM at 0kW. This is normal because we ask to plot only the first point in this time range. In the table before, the first value in the slected time range is 0kw.
* But the total value, circled in blue, does also take in account the time periode before 7AM. And you can see with my mouse that Grafana report also a value for this period. This value is equal to the sum of the energy from 0 to 7AM. it is not plotted, but Grafana does add this to the Range3 total value...

This is this first value that I can't remove.
![](https://github.com/DuduNord/rpi-power-monitor/blob/master/docs/GroupByError.png)