The server and clients work together by writing to sockets that they are both connected to.
This works through an internet protocol called TCP (Transmission Control Protocol).
The server is multithreaded, which means that it can handle multiple clients at the same time. 
It has a broadcaster that broadcasts whatever the server receives, to all the clients conected.

The clients send a serialized object to the socket through an ObjectOutputStream, and the server will recognize this object through an ObjectInputStream since it has the same class of the object, and then it will extract the information from the object, and broadcast the information to all clients.
