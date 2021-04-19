To experimentally verify the correctness of the implementations the LDCB ACID Test Suite was used. 

| Anomaly | SGT              | HIT              | 2PL              | OPT-HIT          |
|---------|------------------|------------------|------------------|------------------| 
|   G0    |                  |                  |                  |                  |
|   G1a   |:white_check_mark:|:white_check_mark:|:white_check_mark:|:white_check_mark:|  
|   G1b   |                  |                  |                  |                  |
|   G1c   |:x:               |:white_check_mark:|:x:               |:white_check_mark:|
|   IMP   |:x:               |:white_check_mark:|:white_check_mark:|:x:               |
|   PMP   |                  |                  |                  |                  |
|   OTV   |                  |                  |                  |                  |
|   FR    |                  |                  |                  |                  |
|   LU    |:x:               |:x:               |:white_check_mark:|:x:               |
|   WS    |                  |                  |                  |                  |

