## MuBA Library
The MuBA library is the responsible to process the data from interfaces threads. The next picture shows an overview of the MuBA library structure:

![MuBAStateMachine](http://gitlab.euridies.com/javi/MuBA/uploads/c74c6396d21eb629a27fea4f84b8b101/MuBAStateMachine.png)

Therefore, the library is based on three protocols:
 * [Transfer protocol](Transfer-protocol). Is the main protocol. All the MuBA frames fits the transfer protocol structure. Furthermore, is the responsible of manage te routing table to know for which interface must go a processed frame.
 * [Configuration protocol](Configuration-protocol). Allows to write/read registers into/from the MuBA dictionary.
 * [Operation protocol](Operation-protocol). Manages the MuBA state machine and execute special actions like a Scan process (addressing method) or the configuration process.

### [MuBA Dictionary](MuBA-dictionary)
The MuBA Dictionary contains a set of registers that allows to the MuBA Node to configure its parameters to get the desired functionality. A register in this diciontary is composed by:
 * **Register index**. Position of hte register in the dictionary
 * **Register access**. Register may be: ReadWrite, Rean Only or Write Only
 * **Register type**. Register may be interpreted as UNSIGNED or SIGNED and as a CHAR or BINARY
 * **Register size**. Size of the register
 * **Register description**. Includes a short string with the meaning of the register. 
 * **Register data**. Value of the register.

### MuBA State Machine
The MuBA state machine is still under development. Current implementation allows to enable or disable the End bus interfaces.

### [Next section](device-support)
### [Go home](home)