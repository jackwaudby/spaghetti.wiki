Welcome to the `spaghetti` wiki!

`spaghetti` contains 3 executables located in `bin/`:
1. `client` executable runs an instance of a `spaghetti_client` 
2. `server` executable runs an instance of a `spaghetti_server`  
3. `datagen` executable generates data and transaction parameters for a given workload. 

The remainder of the code is stored in a library with 5 sub-directories:
* `client` contains the transaction generator (`producer.rs`), management of the tcp connection with the server (`handlers.rs`), and a results logger (`consumer.rs`).
* `server` contains a listener for new client connections.rs (`listener.rs`), client connection management (`handler.rs`), a transaction manager (`manager.rs`), scheduler (`scheduler.rs`), and an in-memory storage layer (`storage/`).
* `common` contains type and traits used by both the client and the server, e.g., the crate's error type, and the `Message` type.
* `workloads` contains the table loaders, transaction profiles, parameter generator, and stored procedures for various workloads.  
* `datagen` contains the files needed to generate data for a workload.