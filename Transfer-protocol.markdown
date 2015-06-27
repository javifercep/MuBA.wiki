## Transfer protocol
Is the core of the MuBA project. Is the responsible of manage all the network and  cast all interface frames into a MuBA frame.

### Functions
#### Transfering and routing data
The main purpose of the transer protocol is to offer a common "platform" to move data from one point of the network, to other. Therefore, a routing mechanism has been developed.
This routing strategy is still under development, but the current implementation is based in a simple routing table. Initially, a MuBA network is going to be composed by few nodes, in a typical analyzing configuration: PC (User interface platform) , [Noodleboard](https://gitlab.euridies.com/javi/Noodleboard) (USB connection to PC and SPI connection to a complement board) and Noodle complement board (like [Chiliboard](https://gitlab.euridies.com/javi/Chiliboard), CAN interface). It means a total of three nodes, that is a very small number to manage it with a simple routing table. Each node interface could be connected to a maximum number of 10 MuBA nodes.
However, other more generic strategies are under study.

#### Translating frames
Each interface has its own frame and protocol, so a common frame and a way to translate all frames to this frame is needed to allow a correct interpretation of all the interfaces messages. The transfer protocol cannot simply to get the message from an interface and put it into the transfer protocol data field because some applications will need a gateway which translates one protocol into other. A description of both protocols is needed and a transalation mechanism too.

There is two kind of frames running thourgh a MuBA node:
 * **MuBA frame**. Contains a transfer protocol frame.
 * **End Bus frame**. Contains an interface frame.

A MuBA frame received by any interface, only needs to be reconstructed into a logical frame. For example, if a MuBA frame is received from SPI, the translation is direct. However, if the frame is received from CAN, the data link layer of this protocol has to be removed. In the similar way, if a MuBA message has to be sent by SPI, there is no issue, but by CAN, the frame has to be encapsulated into the CAN frame and additional information is needed to know which ID must use the CAN frame.

On the other hand, an End bus frame needs to be completely translated. The MuBA dictionary contains a set of registers that give information to the transfer protocol to translate these frames into a MuBA frame. In a similar way, there are other registers that give information to each Bus interface instance to know how to read and write and End bus frame. For example, a end bus frame is received by UART. This frame is composed by sets of ASCII characters, splited by an specific character and the end of frame is indicated by other character too. This information is contained into the MuBA dictionary. The UART instances use the end of frame information to capture the frame and the transfer protocol uses the split character information to know where are located each field of the received frame.

Further information about the translation mechanism can be find in the [MuBA dictionary](MuBA-dictionary)

#### Command management
The transfer protocol contains information about the command to be executed by the destination node. Three commands are possible:
 * **Transfer protocol**. It means that the node must receive the frame and send it through one or more interfaces.
 * **Configuration protocol**. The node must write/read to/from a dictionary register.
 * **Operation protocol**. The node must apply a state machine transition or a special action.

#### Flow control
Not implemented. One field has been reserved for this functionality. The objective is to avoid lost frames or the overflow of the system buffers.

#### Time stamp
Not implemented. The current implementation has an important latency between the moment where the frame is captured by one interface and the time instant where this frame goes out through the destination interface. This is produced by the process time needed to be able to capture all kind of frames. The timestamp tries to give to the application information about the exact capture time.

Other function modes are under study to decrease this latency. 

#### Error management
Not implemented. If an error occurs in the system, this must be signaled.

### Frame
The frame is composed by a header, data and a CRC:

| Destination ID | Command | Size      | Source ID | Flow Control | Time Stamp | Data        | CRC     |
| -------------- | --------| ----------| --------- | ------------ | ---------- | ----------- | ------- |
| 1 byte         | 1 byte  | 2 bytes   | 1 byte    | 1 byte       | 4 bytes    | Size bytes  | 2 bytes |

 * **Destination ID**. Contains the address of the destination node.
 * **Command**. Contains the command to e execute by the destionation node.
 * **Size**. Contains the size of the data field.
 * **Soruce ID**. Contains the address of the source node.
 * **Flow control**. Not implemented.
 * **Time stamp**. Not implemented.
 * **Data**. Contains data to be processed or transfered.
 * **CRC**. Not implemented

### Operation
There are two ways to use the transfer protocol:
 * Send a MuBA frame directly to a node with a command.
 * Capture data from an interface and generate the MuBA frame.

The first is processed directly by the transfer protocol. The second has to generate a MuBA frame using the parameters in the MuBA dictionary. For example, in a network with two nodes, 1 and 2, the node 1 has a LIN interface (end bus) linked to the node 2. This information is stored into the MuBA dicitionary. Once a frame is captured from the LIN interface, the generated transfer protocol takes the next information:
 * **Destination ID**. From MuBA Dictionary
 * **Command**. As the LIN interface is an end bus, the command is Transfer protocol.
 * **Size**. Size of the captured and casted frame
 * **Source ID**. 1 + interface identification.
 * **Data**. Captured and casted frame.
The most dificult part is to generate the correct address of the destionation ID.

#### Addressing
An MuBA node address is divided into two fields:
 * Node "instance" ID. Is unique in the network.
 * interface ID. Is a local address.
All MuBA nodes has an identifier for each interface. This allows to send a frame through a unique interface, despite the MuBA node has more. 

Therefore, the destination ID and source ID address are composed by this 2 identifiers:

| Node address |           |
| -------------|---------- |
| Node ID | Interface ID  | 
| 5 MSB bits | 3 LSB bits |

### [Next section](configuration-protocol)
### [Go home](home)
