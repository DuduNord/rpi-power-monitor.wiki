How to make it differently ? How to get these data withour Grafana ? Well, we could think about some other solutions.

We can for example:

### 1. Change the database and the Python code to add more field to store the hour and day value : 
You can then in Grafana select all values with the HOUR value between 2 and 4.

### 2. Change the Python code to integrate in the current database the different time range in the CT value: 
The RPI-Power-Monitor does store the CT number as a string and not a number. Also the Influx database is doing the same. if you do not want to change the database but modify the Python, you can add in the code some tests to add a value or a letter to the CT number. You should be able then to store, instead of a number from 0 to 5, different informations like : 
1. add 2 letters to show the day of the week : Mo1, Tu2, We3, Th4, Fr5, Sa0, Su3
2. add another number that would represent the time range. You can run easy queries : if you assign the number 1 to 5 for the time ranges, you can adjust your query by searching only the CT number 12 for the CT N°2 in the time range n°1. In this case the RPI should be (I guess) configured to have its date & time adjusted to your local time zone and not the UTC. And value CT=77 will of course report no data.
3. add 2 numbers to show the hour of the day, instead of the time range. The advantage is that you can keep the time zone query in Grafana, by searching many CT number. The constraint is that you can get quickly a lot of possible CT number. If you want to add 2 CTs (2 and 3 for example) for a time range from 9AM to 2PM, you need to list all options : 092 / 093 / 102 / 103 / 112 / 113 / 122 / 123 / 132 / 133. Maybe you can play with the REGEX expressions (REGEX may allow you to select all hours for the CT N°3 by searching for CT= '..3') but I did not know/try this. Maybe you can check this page : https://community.grafana.com/t/is-it-possible-to-definie-variable-template-with-regex/1391/2 that talk about "a capturing group: ```/(..).*/```


CONSTRAINT: each time you need to change the time ranges, you need to touch and modify the pythin code. Not easy.... And be careful about the local time and daylight saving timing. You will not be able to change these values in old data !! 

### 3. Find a mix between these 3 solutions

### 4. Find another tool than Grafana
Here this is up to you.