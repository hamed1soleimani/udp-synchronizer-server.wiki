# Architecture
###Class Diagram
server of udp-synchronizer consists of 6 classes and a main program. here is class diagram:
![udp-synchronizer class diagram](http://i.imgur.com/n27FvmH.png)

###State Diagram
The program has 3 additional thread created by Chunk/Message consumer and also UDPServer.

There is a synchronization mechanism for interaction between these threads. UDPServer thread communicate with each of consumer threads with a queue, a mutex lock and a condition variable. consumer threads wait for lock to be available after that checks the size of queue and if it's greater than 0 dequeue an element from queue and release the lock. after that they start to process the element. note that consumer release the lock before start processing the element to let the lock be available for UDPServer during processing of element. if size of queue is 0 consumer sleeps until receive a signal from condition variable. here is state diagram of consumer threads:
![consumer threads state diagram](http://i.imgur.com/AVxJcXq.png)

UDPserver thread waits for a new packet. When a new packet is available UDPServer evaluates its checksum and find the type of packet (Message or Chunk) from its format explained below. After that UDPServer wait for related lock to be available and enqueue the Message/Chunk to it and notify the condition variable to wakes related thread up. Here is state diagram of UDPServer:
![UDPServer state diagram](http://i.imgur.com/mSkPBJ9.png)

###Data Model
Packets are devided into 2 types (Message, Chunk). So what is difference between them?
As mentioned before this program will receive synchronization events from client to sync 2 folders on client and server. Events are create/remove file and create/remove folder. 3 of them only need name of file/folder to create or remove, but to create file we need file contents too. So events are categorized into 2 category (Message and Chunk). Message for create/remove folder and remove file, Chunk for create file. Also we cant send big files in a packet to server so we should split files into several chunks and send the chunks to server. Here is format of chunk and message:
![Chunk/Message format](http://i.imgur.com/dSIQPVN.png)

Fields are separate by ;. As you can see first 20 bytes in each of them is checksum. It used for evaluating correctness of the package. After the checksum there is a 2 byte field called type that determine the type of message.

In message type packages there is operation type (one of CREATE_DIR, REMOVE_FILE, REMOVE_DIR) and filename fields after the type field. 

In Chunk type packages after the checksum there is file name, start location of the chunk on the file and contents field.

###References
* Bjarne Stroustrup, 2013. The C++ Programming Language. 4 Edition. Addison-Wesley Professional.
* An asynchronous UDP daytime server. Available from: <http://www.boost.org/doc/libs/1_35_0/doc/html/boost_asio/tutorial/tutdaytime6.html>. [7 Jan 2016]
* Boost Filesystem Library Reference Documentation. Available from: <http://www.boost.org/doc/libs/1_60_0/libs/filesystem/doc/reference.html>. [13 Jan 2016]
