To experimentally verify the correctness of the implementations the [LDCB ACID Test Suite](http://mit.bme.hu/~szarnyas/ldbc/ldbc-acid-tpctc2020-camera-ready.pdf) was used. 

| Anomaly | SGT              | HIT              | 2PL              | OPT-HIT          |
|---------|------------------|------------------|------------------|------------------| 
|   G0    |:x:               |:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|
|   G1a   |:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|  
|   G1b   |:large_orange_diamond:|:large_orange_diamond:|:large_orange_diamond:|:large_orange_diamond:|
|   G1c   |:x:               |:heavy_check_mark:|:x:               |:heavy_check_mark:|
|   IMP   |:x:               |:heavy_check_mark:|:heavy_check_mark:|:x:               |
|   PMP   |:large_orange_diamond:|:large_orange_diamond:|:large_orange_diamond:|:large_orange_diamond:|
|   OTV   |:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|
|   FR    |:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|
|   LU    |:x:               |:x:               |:heavy_check_mark:|:x:               |
|   WS    |                  |                  |                  |                  |

### Comments
* `G1b` cannot be implemented as `spaghetti` does not support multiple writes to the same object within a transaction. 
* `PMP` cannot be implemented as `spaghetti` does not support predicate-based operations.