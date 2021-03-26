In `spaghetti`, a client's configuration is set in `Client.toml`, a server's configuration is set in `Server.toml`, and datagen's configuration is set in `Generator.toml`.
There are test configuration files for each concurrency control protocol set in `Test-<protocol>.toml` and for each workload in `Test-<workload>.toml` 

## `Client.toml`
* `address`: **string**. The server address.
* `port`: **int**. The server port.
* `log`: **string**. Possible values are: `info` and `debug`.
* `transactions`: **int**. Number of transactions to generate.
* `workload`: **string**. Possible values are: `tatp`, `smallbank`, and `tpcc`.
* `mpsc_size`: **int**. Capacity of mpsc channels used to link tokio tasks.

## `Server.toml`
* `address`: **string**. The server address.
* `port`: **int**. The server port.
* `log`: **string**. Possible values are: `info` and `debug`.
* `timeout`: **int**. Duration the server waits idle for connections before shutting down.
* `load`: **bool**. Set `true` if loading from `.csv `files, `false` will generate new data whilst loading. 
* `mpsc_size`: **int**. Capacity of mpsc channels used to link tokio tasks.
* `protocol`: **string**. Possible values are: `2pl`, `sgt`, and `hit`.
* `workers`: **int**. Number of workers in the thread pool; `2pl` and `hit` only.
* `workload`: **string**. Possible values are: `tatp`, `smallbank`, and `tpcc`. 
* `warmup`: **int**. Number of transactions to discard during the warmup phase.

In each file there is a number of workload-specific parameters that must be set.

### TPCC
* `warehouses`: **int**. Number of warehouses.
* `districts`: **int**. Number of districts per warehouse.
* `customers`: **int**. Number of customers per district. 
* `max_items`: **int**. Max number of items.

### TATP
* `subscribers`: **int**. Number of subscribers.

### SmallBank
* `accounts`: **int**. Number of accounts in the `Accounts` table. Default: `18000`.
* `balance_mix`: **bool**.  Set `true` if wanting to use the mix with 60% balance transactions. Default: `false`.
* `hotspot_use_fixed_size`: **bool**. Set `true` to use fixed size hotspot, `false` calculates hotspot using `hotspot_percentage`. Default: `false`.
* `hotspot_percentage`: **float**. Percentage of accounts to use in hotspot. Default: `0.25`.
* `hotspot_fixed_size`: **int**. Fixed size hotspot. Default: `100`.
* `min_balance`: **int**. Min balance of an account. Default: `10000`.
* `max_balance`: **int**. Max balance of an account. Default: `50000`.
* `send_payment_amount`: **float**. Amount sent between accounts. Default: `5.0`. 
* `deposit_checking_amount`: **float**.  Amount deposited in the checking account. Default: `1.3`. 
* `transact_savings_amount`: **float**. Amount deposited in the savings account. Default: `20.20`. 
* `write_check_amount`: **float**. Value of check. Default: `5.0`.