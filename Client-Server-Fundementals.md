The Gremmer project will be split into a client and a server application. The client application will make requests for services or resources from the server. The server fulfills these requests using the database by sending the results from the database back to the client.

This communication is done through sockets. This message is in essence just a bunch of bytes. Therefore, the developers who will be responsible for the socket communication must have a great understanding of the variable types in C# and its corresponding bytes/bits where byte = 8 bits. And integer is 32 bits (4 bytes).

The Client-Server Architecture must be applied to ensure that a user is not able to decompile our code and access the database. The client should only contain UI and Client logic, such as printing. Processes (which converse client input into server output) are only to be found in the server and thus not accessible when the client is decompiled. 

Related Material:
* [Client-Server Model](https://searchnetworking.techtarget.com/definition/client-server) (Read)
* [How to C# Socket Programming](http://csharp.net-informations.com/communications/csharp-socket-programming.htm) (Read and navigate for more)
* [C# Data Types](https://www.tutorialsteacher.com/csharp/csharp-data-types) (Read)