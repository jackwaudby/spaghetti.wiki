## Results

To experimentally verify the correctness of the implementations the [LDCB ACID Test Suite](http://mit.bme.hu/~szarnyas/ldbc/ldbc-acid-tpctc2020-camera-ready.pdf) was used. 
Each test ran `1000` transactions.

| Anomaly | O-SGT                | HIT                  | 2PL                  | OPT-HIT              | B-SGT                |
|---------|----------------------|----------------------|----------------------|----------------------|----------------------| 
|   G0    |:heavy_check_mark:    |:heavy_check_mark:    |:x:                   |:heavy_check_mark:    |:heavy_check_mark:    |
|   G1a   |:heavy_check_mark:    |:heavy_check_mark:    |:heavy_check_mark:    |:heavy_check_mark:    |:heavy_check_mark:    | 
|   G1b   |:large_orange_diamond:|:large_orange_diamond:|:large_orange_diamond:|:large_orange_diamond:|:x:                   |
|   G1c   |:heavy_check_mark:    |:heavy_check_mark:    |:x:                   |:heavy_check_mark:    |:x:                   |
|   IMP   |:heavy_check_mark:    |:heavy_check_mark:    |:heavy_check_mark:    |:heavy_check_mark:    |:x:                   |
|   PMP   |:large_orange_diamond:|:large_orange_diamond:|:large_orange_diamond:|:large_orange_diamond:|:x:                   |
|   OTV   |:heavy_check_mark:    |:heavy_check_mark:    |:heavy_check_mark:    |:heavy_check_mark:    |:x:                   |
|   FR    |:heavy_check_mark:    |:heavy_check_mark:    |:heavy_check_mark:    |:heavy_check_mark:    |:x:                   |
|   LU    |:heavy_check_mark:    |:heavy_check_mark:    |:heavy_check_mark:    |:heavy_check_mark:    |:x:                   |
|   WS    |:heavy_check_mark:    |:heavy_check_mark:    |:x:                   |:heavy_check_mark:    |:x:                   |

### Comments
* `G1b` cannot be implemented as `spaghetti` does not support multiple writes to the same object within a transaction. 
* `PMP` cannot be implemented as `spaghetti` does not support predicate-based operations.

## Implementing a test 
1. Make schema changes in `schema/acid_schema.txt` (optional)
2. Make changes to datagen in `src/datagen/acid.rs` (optional)
2. Make changes to loader in `src/workloads/acid/loader.rs` (optional)
3. Add transaction profiles and generator to `src/workloads/acid/paramgen.rs`
4. Add transaction procedures to `src/workloads/acid/procedures.rs`
5. Register transaction procedures in `src/embedded/manager.rs`
6. Add anomaly check to `tests/common/mod.rs`
7. Register with protocol test files in `tests/acid_*.rs`

