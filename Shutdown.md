`spaghetti` has 3 termination scenarios: 
1. Normal shutdown, the requested number of transactions are generated.
2. Client terminates mid-execution. 
3. Server terminates mid-execution. It is possible messages are dropped in this event.

## Client 
The client is separated into 4 tasks. 

### Producer 
Functionality: generate transaction parameters for a given workload and send them to the write handler. 
Termination:
1. After `N` transactions have been sent to the write handler a close connection message is sent. This task is then dropped. 
2. Whilst generating transactions the producer listening for client shutdown. If received from the main thread, a close connection message is sent. This task is then dropped. 
3. If the server is terminated mid-execution the write handler closes the channel from the producer preventing further transactions to be generated. This task is then dropped.

### Write Handler
Functionality: accepts `Message`s from the `Producer` and write them to the TCP stream.

Termination:
1. (and 2.) Producer sends a `CloseConnection` message. The task is then dropped. 
3. The TCP stream is closed and the channel from the producer is closed. The task is then dropped. 

### Read Handler
Functionality: parses `Message`s from the TCP stream and sends them the `Consumer`.

Termination:
1. (2. and 3.) a `ConnectionClosed` message is received and the task dropped. 

### Consumer 
Functionality: logs transaction results. 

Termination:
1. (2. and 3.) a `ConnectionClosed` message is received and the task dropped. The main thread waits on the completion of this task. 

## Server
TODO
