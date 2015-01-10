The different modules have an ID pin that is used to identify what type of module it is. This is done in an analog way where each module is assigned a voltage range for the ID pin. On each module there is a voltage divider that divides the V_LOGIC supply to whatever voltage that module is assigned to. This is then read by the data processor board with an A/D-converter.

In order to make sure more modules can be added in the future there are in total 16 different voltage levels.

| ID | Low limit | 3.3V Low | 5V Low | Middle | 3.3V Middle | 5V Middle | High limit | 3.3V High | 5V High |
| -- | --------- | -------- | ------ | ------ | ----------- | --------- | ---------- | --------- | ------- |
| 0 | 0 % | 0 V | 0 V | 3,125 % | 0,103 V | 0,156 V | 6,25 % | 0,206 V | 0,313 V |
| 1 | 6,25 % | 0,206 V | 0,313 V | 9,375 % | 0,309 V | 0,469 V | 12,5 % | 0,413 V | 0,625 V |
| 2 | 12,5 % | 0,413 V | 0,625 V | 15,625 % | 0,516 V | 0,781 V | 18,75 % | 0,619 V | 0,938 V |
| 3 | 18,75 % | 0,619 V | 0,938 V | 21,875 % | 0,722 V | 1,094 V | 25 % | 0,825 V | 1,25 V |
| 4 | 25 % | 0,825 V | 1,25 V | 28,125 % | 0,928 V | 1,406 V | 31,25 % | 1,031 V | 1,563 V |
| 5 | 31,25 % | 1,031 V | 1,563 V | 34,375 % | 1,134 V | 1,719 V | 37,5 % | 1,238 V | 1,875 V |
| 6 | 37,5 % | 1,238 V | 1,875 V | 40,625 % | 1,341 V | 2,031 V | 43,75 % | 1,444 V | 2,188 V |
| 7 | 43,75 % | 1,444 V | 2,188 V | 46,875 % | 1,547 V | 2,344 V | 50 % | 1,65 V | 2,5 V |
| 8 | 50 % | 1,65 V | 2,5 V | 53,125 % | 1,753 V | 2,656 V | 56,25 % | 1,856 V | 2,813 V |
| 9 | 56,25 % | 1,856 V | 2,813 V | 59,375 % | 1,959 V | 2,969 V | 62,5 % | 2,063 V | 3,125 V |
| 10 | 62,5 % | 2,063 V | 3,125 V | 65,625 % | 2,166 V | 3,281 V | 68,75 % | 2,269 V | 3,438 V |
| 11 | 68,75 % | 2,269 V | 3,438 V | 71,875 % | 2,372 V | 3,594 V | 75 % | 2,475 V | 3,75 V |
| 12 | 75 % | 2,475 V | 3,75 V | 78,125 % | 2,578 V | 3,906 V | 81,25 % | 2,681 V | 4,063 V |
| 13 | 81,25 % | 2,681 V | 4,063 V | 84,375 % | 2,784 V | 4,219 V | 87,5 % | 2,888 V | 4,375 V |
| 14 | 87,5 % | 2,888 V | 4,375 V | 90,625 % | 2,991 V | 4,531 V | 93,75 % | 3,094 V | 4,688 V |
| 15 | 93,75 % | 3,094 V | 4,688 V | 96,875 % | 3,197 V | 4,844 V | 100 % | 3,3 V | 5 V |