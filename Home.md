# udp-synchronizer-server
server of udp-synchronizer consists of 6 classes and a main program. here is class diagram:
![udp-synchronizer class diagram](http://i.imgur.com/n27FvmH.png)

the program has 3 additional thread created by Chunk/Message consumer and also UDPServer.

there is a synchronization mechanism for interaction between these threads. UDPServer thread communicate with each of consumer threads with a queue, a mutex lock and a condition variable. consumer threads wait for lock to be available after that checks the size of queue and if it's greater than 0 dequeue an element from queue and release the lock. after that they start to process the element. note that consumer release the lock before start processing the element to let the lock be available for UDPServer during processing of element. here is state diagram of consumer threads:
![consumer threads state diagram](http://i.imgur.com/AVxJcXq.png)


