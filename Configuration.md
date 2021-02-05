`spaghetti`'s configuration is set in `Settings.toml`. Test configuration is set in `Test.toml`. There are a set of parameters common across workloads and a set of parameters dependent on the chosen workload.

### Common
* `address`: **string**. The server address.
* `port`: **int**. The server port.
* `log`: **string**. Possible values are: `info` and `debug`.
* `transactions`: **int**. Number of transactions to generate.
* `workload`: **string**. Possible values are: `tatp` and `tpcc`.
* `protocol`: **string**. Possible values are: `2pl` and `sgt`.

### TPCC specific
* `warehouses`: **int**. Number of warehouses.
* `districts`: **int**. Number of districts per warehouse.
* `customers`: **int**. Number of customers per district. 
* `max_items`: **int**. Max number of items.

### TATP
* `subscribers`: **int**. Number of subscribers.
