## Spatial Aggregation Functions
 Aggregation performed spatially across the study area, producing a single value.

### Avg_S
* Syntax: `Avg_S(grid)` returns the mean of all cell values for each passed grid.
* Example:
```sql
/*Calculate the global hourly mean land surface temperature(TSURF) for 10/2010.*/
SELECT time, Avg_S(grid) FROM MST1NXMLD 
WHERE variable = "TSURF" AND year = 2010 AND month=10 ORDER BY time
```
### Max_S
* Syntax: `Max_S(grid)` returns the maxima of all cell values for each passed grid.
* Example:
```sql
/*Caculate the maximum monthly liquid water convective precipitation(PRECCU) in 1998.*/	
SELECT month, Max_S(grid) FROM MATMNXINT 
WHERE variable = "PRECCU" AND year = 1998 ORDER BY month
```
### Min_S
* Syntax: `Min_S(grid)` returns the minima of all cell values for each passed grid.
* Example:
```sql
/*Find the lowest land surface temperature at 6PM(UTC) for each day in July 2000.*/	
SELECT day, Min_S(grid) FROM MST1NXMLD 
WHERE variable = "TSURF" AND year = 2000 AND month=7 AND hour = 18 ORDER BY day
```
### Sum_S
* Syntax: `Sum_S(grid)` returns the sum of all cell values for each passed grid.
* Example:
```sql
SELECT Sum_S(grid) FROM MATMNXINT
WHERE variable = "PRECCU" AND year = 1980 AND month = 9
```
### Count_S
* Syntax: `Count_S(grid)` returns the number of cells for each passed grid.
* Example:
```sql
SELECT Count_S(grid) FROM MST1NXMLD 
WHERE variable = "TSURF" AND time = 2010100104
```

## Temporal Aggregation Functions
 Aggregation performed temporally along the timestamps for each cell location, 
 producing a single grid. 
 These functions are usually used with GROUP BY keyword and combined with other 
 functions, such Avg_S and Render, to produce the result.

### Avg_T
* Syntax: `Avg_T(grid)` returns the mean value of each cell location for a specified time resolution.
* Example:
```sql
/*Calculate the monthly mean land surface temperature(TSURF) for 2010 based on the hourly data. */
SELECT month, Avg_S(Avg_T(grid)), Render(Avg_T(grid)) FROM MST1NXMLD 
WHERE variable = "TSURF" AND year = 2010 
GROUP BY month ORDER BY month
```
### Sum_T
* Syntax: `Sum_T(grid)` returns the sum of each cell for a specified time resolution.
* Example:
```sql
SELECT month,day, Max_S(Sum_T(grid)) FROM MST1NXMLD 
WHERE variable = "TSURF" AND year = 2010 AND month=5 GROUP BY day
```
### Std_T, StdSample_T
* Syntax: `Std_T(grid)` returns the standard deviation of each cell location for a specified time period.
* Example:
```sql
/*Calculate the standard deviation of the July precipitation(PRECCU) for each cell location from 1979 to 2015*/
SELECT Render(Std_T(grid)) FROM MATMNXINT
WHERE variable = "PRECCU" AND year BETWEEN 1979 and 2015 AND month = 7
```
### Variance_T,VarianceSample_T 
* Syntax: `Variance_T(grid)` returns the variance of each cell location for a specified time period.
* Example:
```sql
/*Calculate the variance of the July precipitation(PRECCU) for each cell location from 1979 to 2015*/
SELECT Render(Variance_T(grid)) FROM MATMNXINT
WHERE variable = "PRECCU" AND year BETWEEN 1979 and 2015 AND month = 7
```
