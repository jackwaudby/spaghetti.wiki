In `spaghetti`, a client's configuration is set in `Client.toml` and a server's configuration is set in `Server.toml`.
There are test configuration files for each concurrency control protocol set in `Test-<protocol>.toml`. 

## `Client.toml`
* `address`: **string**. The server address.
* `port`: **int**. The server port.
* `log`: **string**. Possible values are: `info` and `debug`.
* `transactions`: **int**. Number of transactions to generate.
* `workload`: **string**. Possible values are: `tatp` and `tpcc`.
* `mpsc_size`: **int**. Capacity of mpsc channels used to link tokio tasks.

Each workload then has a number of workload-specific parameters that must be set.

### TPCC
* `warehouses`: **int**. Number of warehouses.
* `districts`: **int**. Number of districts per warehouse.
* `customers`: **int**. Number of customers per district. 
* `max_items`: **int**. Max number of items.

### TATP
* `subscribers`: **int**. Number of subscribers.
