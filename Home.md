Welcome to the `spaghetti` wiki!

`spaghetti` contains a `client` executable and a `server` executable in `bin/`.

The remainder of the code is stored in a library with 4 sub-directories:
* `client` contains the transaction generator (`producer.rs`), management of the tcp connection with the server (`handlers.rs`), and a results logger (`consumer.rs`).
* `server` contains a listener for new client connections.rs (`listener.rs`), client connection management (`handler.rs`), a transaction manager (`manager.rs`), scheduler (`scheduler.rs`), and an in-memory storage layer (`storage/`).
* `common` contains type and traits used by both the client and the server, e.g., the crate's error type. 
* `workloads` contains the table loaders, transaction profiles, parameter generator, and stored procedures for various workloads.  
