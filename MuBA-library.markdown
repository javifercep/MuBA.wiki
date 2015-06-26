## MuBA Library
The MuBA library is the responsible to process the data from interfaces threads. The next picture shows an overview of the MuBA library structure:

![MuBAStateMachine](http://gitlab.euridies.com/javi/MuBA/uploads/c74c6396d21eb629a27fea4f84b8b101/MuBAStateMachine.png)

Therefore, the library is based on three protocols:
 * [Transfer protocol](Transfer-protocol). Is the main protocol. All the MuBA frames fits the transfer protocol structure. 
 * [Configuration protocol](Configuration-protocol).
 * [Operation protocol](Operation-protocol).