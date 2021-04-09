## TATP 

| Scale Factor | Subscribers | Time | Weight |
| ------------ | ------------|------|--------|
| 1            |  100000     | 19.3s| 34M    |
| 2            |  200000     | 37.5s| 67M    |
| 5            |  500000     | 97.3s| 166M   |
| 10           |  1000000    | 199s | 345M   |
| 20           |  2000000    | 406s | 688M   |
| 50           |  5000000    | ||

A TATP with population size of 1,000,000 gives the following table cardinalities for the benchmark:
+ `Subscriber` = 1,000,000 rows
+ `Access_Info` ≈ 2,500,000 rows
+ `Special_Facility` ≈ 2,500,000 rows
+ `Call_Forwarding` ≈ 3,750,000 rows 
   

## SmallBank 
| Scale Factor | Accounts    | Time | Weight |
| ------------ | ------------|------|--------|
| 1            |  18000      |  <1s |    <1M |
| 10           |  180000     |  <1s |    8M  |
| 100          |  1800000    |  8s  |    86M |


A SmallBank with population size of 18,000 gives the following table cardinalities for the benchmark:
+ `Accounts` = 18,000 rows
+ `Savings` = 18,000 rows
+ `Checking` = 18,000 rows

