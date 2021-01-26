`spaghetti`'s configuration is set in `Settings.toml `

Compulsory:
```
# Server address
address = "127.0.0.1"
# Server port 
port = 6142
# Log level 
log = "info"
# Transactions to generate
transactions = 100
# Workload type 
workload = "tatp"
```
TPCC specific:
```
warehouses = 5
districts = 10
customers = 100
max_items = 100
```
TATP specific:
```
subscribers = 10
```