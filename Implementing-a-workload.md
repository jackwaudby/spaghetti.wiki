Workloads reside in `src/workloads/`.
They must have:
- `loader.rs`: contains code for (i) generating and loading data at runtime and (ii) loading from csv files.
- `paramgen.rs`: contains code for generating transaction profiles. 
- `procedure.rs`: contains workload's stored procedures.
- `keys.rs`: contains primary keys of tables.

Schema is stored in `./schema`.

Add workload breakdown in `src/common/statistics.rs`

Additionally, in order to generate csv files in `src/datagen` a `<workload-name>.rs` must be implemented.
This generates records that are then serialised when `bin/datagen.rs` in run.