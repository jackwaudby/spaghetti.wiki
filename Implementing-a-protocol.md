To implement `<new-protocol>`: 
* Place files in `src/server/scheduler/`
* Implement the `Scheduler` trait
* Implement error logic in `scheduler/new-protocol/error.rs`
* Implement metrics in `src/common/statistics.rs`
* Add to `pool.rs`
* Add to `scheduler.rs`
* Add to `row.rs` (optional)