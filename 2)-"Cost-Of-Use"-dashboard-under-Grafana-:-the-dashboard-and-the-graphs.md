When I checked the different tools, I found that we can really customise the panels. And also make some calculation.
Every query and serie calculation/organisation are done in the bottom of the page, in Query and Transform tabs. The color/visual effects are done in the options on the right.

# GRAPH
The graph is used to get an overview over a time range. What you can customise : 
* RED ARROW : You need to add the 5 different queries (starting from A, one per period) to see on a same graph different curves. 
* ORANGE ARROW : in the Field menu or in the Axis menu, you can change the unit (€, Wh, KWh). If you select Wh, Grafana will change automatically to KWh if needed.
* BLUE ARROW : in Series Overrides, you can change the color of each curves and some other parameters. You have to write first the serie's name in "Alias" box
* PINK ARROW : "Display" does allow you to change the graph in line, bar, points, change the dot size, etc.
* GREEN ARROW : the "Legend" menu does allow to make some calculation with all numbers, like total, You can add on the bottom of the graph some calculation for each serie, like the total, mean, max... It is displayed then, per serie, at the bottom of the graph
* PURPLE ARROW : In "Time Region", you can add some vertical lines and/or some area, and select the color. I use this to highlight the different time range. You can also highlight the weeks of the day or the weekend.

![](https://github.com/DuduNord/rpi-power-monitor/blob/master/docs/GrafanaGraph.png)

# NUMBERS
If you want to display numbers instead of a graph, you can use a "STAT" button that you can select in "Visualisation" tab (on the right).
* GREEN BOX : You can reuse the same queries than before and ask the "STAT" tool to make a sum of all values, to get the total. This is done in the "Display" tab. You will have SHOW tab and can select the button "CALCULATE". Just below, a drop-down menu to show the formula (Total, First, Last, Mean...). You can ten play with other options.
You can then enter the queries you want. In my case, I use this with 5 queries to get the cost per time range.

There are also 2 options that are very nice:
* RED BOX : Instead of using queries, you can reuse another graph from the dashboard. To do so, you have to tell Grafana that you want to use something in the dashboard instead of the "Power_Monitor" database and queries. Then you can select the graph that will be used. Once you select it, you will see the 5 differents datas that are calculated.
![](https://github.com/DuduNord/rpi-power-monitor/blob/master/docs/GrafanaValue.png)

We have our data and need now to rework them to concatenate the ranges togeher. This will be in TRANSFORM tab. 
* ADD FIELD FROM CALCULATION : this is used to concatenate 2 series in a new one. I made 2, to concatenate the 2 normal price range and the 2 low cost range. You can see the old series (GRAY) and the 3 new (ORANGE). You can also see the 3rd "ADD FIELD FROM CALCULATION" to calculate the total price. Here I will create the value called "TOTAL" (PURPLE) that is the sum of the selected series (GRAY).
* ORGANIZE FIELD : this is used to hide and arrange the different values. You can also change the name, if you want. Here I do not need to show the series that have been added (Pleine1/2 and Creuse1/2), this is done with the small eyes in YELLOW box.

IMPORTANT : each operation in this TRANSFORM tab are made one after each other. For example, to arrange the numbers and hide some, you need first to create all. So make sure to add the series before ordering them.
![](https://github.com/DuduNord/rpi-power-monitor/blob/master/docs/GrafanaValueTransform.png)