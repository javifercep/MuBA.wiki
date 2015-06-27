## Configuration protocol
Is the interface to access to the [MuBA Dictionary](Muba-Dictionary)

### Functions
#### Read and write dictionary registers
The main purpose is to offer an interface to read and write dictionary registers.

#### Give register information
In order to avoid additional files to the application like EDS files for some protocols, the application can access to a short description of all registers. This description is stored in the MuBA node.
On the other hand, an automatic register identification process is under study to be able to read all the registers descriptions at once when a MuBA node is been configured by the first time in an application.

#### Generate dinamic registers
This feature is not implemented and is under study. It could be interesting to generate dinamically new registers in run time. 

### [Next section](operation-protocol)
### [Go home](home)


### Frame
The frame is fited into the data field of a transfer protocol and is composed by a header and a data field:

| Register ID | Type & access | Data                                   |
| ----------- | --------------| -------------------------------------- |
| 2 byte      | 1 byte        | Transfer protocol size field - 3 bytes | 

 * **Register ID**. Contains the address of the register to be read or write.
 * **Type & access**. Contains the type and the access that is requested. The 4 MSB indicate the access and the 4 LSB indicate the data type.
 * **Data**. Contains the value register or other datas in function of the requested operation.

### Operation
There are three individual operation and combinations between them:
 * **Read operation**. The source MuBA node request a register value of the destination MuBA node.
 * **Write operation**. The source MuBA node writes the register value of the destination MuBA node.
 * **Read description**. The source MuBA node request the register description of the destination MuBA node.

#### Read operation
The read operation is composed by two frames: The request frame of the source MuBA node and the reply frame of the destination MuBA node.

Therefore a read operation will be something like this.

**Source MuBA node**

| Register ID    | Type & access | Data                                   |
| -------------- | --------------| -------------------------------------- |
| 0x0000 - 0xFFFF| 0x10          | Nothing                                | 

**Destination MuBA node**

| Register ID    | Type & access | Data                                   |
| -------------- | --------------| -------------------------------------- |
| 0x0000 - 0xFFFF| 0x0X          | Register value                         |

#### Write operation
The write operation is composed by one frames: The request frame of the source MuBA node.

Therefore a write operation will be something like this.

**Source MuBA node**

| Register ID    | Type & access | Data                                   |
| -------------- | --------------| -------------------------------------- |
| 0x0000 - 0xFFFF| 0x2X          | New register value                     | 


### Read descripion operation
The read description operation is composed by two frames: The request frame of the source MuBA node and the reply frame of the destination MuBA node.

Therefore a read description operation will be something like this.

**Source MuBA node**

| Register ID    | Type & access | Data                                   |
| -------------- | --------------| -------------------------------------- |
| 0x0000 - 0xFFFF| 0x40          | Nothing                                | 

**Destination MuBA node**

| Register ID    | Type & access               | Data                                   |
| -------------- | ----------------------------| -------------------------------------- |
| 0x0000 - 0xFFFF| Type & access from register | Register size & register description   |

Note that the type & access value in the reply is the value of the dictionary register and not a command like in the other operations. The data field is composed by 2 bytes indicating the size of the register plus a string with the short register description.

#### Combined operations
The three operation can be combined in a single request for a faster execution. Any combination is possible but always following the next execution priority:
 * Write operation
 * Read description operation
 * Read opeation
In a full access request, the resulting sequence is:

**Source MuBA node**

| Register ID    | Type & access | Data                                   |
| -------------- | --------------| -------------------------------------- |
| 0x0000 - 0xFFFF| 0x7X          | Nw register value                         | 

**Destination MuBA node**

| Register ID    | Type & access               | Data                                                  |
| -------------- | ----------------------------| ----------------------------------------------------- |
| 0x0000 - 0xFFFF| Type & access from register | Register size & register description & register value |

#### Write description operation
This mode is under study. This operation will be used to create registers during run time.