# Transport Layer 
Spaghetti's transport layer is implemented using the `tokio` async I/O crate.
A client connects to a server via TCP and splits the socket into a read and write streams each managed by seperate tasks. 
A parameter generator sends transactions to the write task which handles serialization. 
Note, the write TCP handle is wrapped with a `BufWriter` buffer. 
The read handle is wrapped with a custom buffer and sends responses to a response handler tasks which deserializes and logs responses. 