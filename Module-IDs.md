The different modules have an ID pin that is used to identify what type of module it is. This is done in an analog way where each module is assigned a voltage range for the ID pin. On each module there is a voltage divider that divides the V_LOGIC supply to whatever voltage that module is assigned to. This is then read by the data processor board with an A/D-converter.

In order to make sure more modules can be added in the future there are in total 16 different voltage levels.
ID | Middle | 3.3V Middle | 5V Middle
| --- | --- | --- | --- | --- | --- |
0 | 3,125 % | 0,103 V | 0,156 V
1 | 9,375 % | 0,309 V | 0,469 V
2 | 15,625 % | 0,516 V | 0,781 V
3 | 21,875 % | 0,722 V | 1,094 V
4 | 28,125 % | 0,928 V | 1,406 V
5 | 34,375 % | 1,134 V | 1,719 V
6 | 40,625 % | 1,341 V | 2,031 V
7 | 46,875 % | 1,547 V | 2,344 V
8 | 53,125 % | 1,753 V | 2,656 V
9 | 59,375 % | 1,959 V | 2,969 V
10 | 65,625 % | 2,166 V | 3,281 V
11 | 71,875 % | 2,372 V | 3,594 V
12 | 78,125 % | 2,578 V | 3,906 V
13 | 84,375 % | 2,784 V | 4,219 V
14 | 90,625 % | 2,991 V | 4,531 V
15 | 96,875 % | 3,197 V | 4,844 V
<p align="center">
<em>Table 1. Middle level for ID detection</em>
</p>

The ID voltages will be different depending on the voltage of V_LOGIC as can be seen in the table above.
- For **3.3 V** there is a difference of **0.20625 V** between each ID
- For **5 V** there is a difference of **0.3125 V** between each ID