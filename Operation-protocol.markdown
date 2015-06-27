## Operation protocol
Is the interface that manages the MuBA node state machine and execute special actions. This module is modified continuosly looking for the best strategy.

### Functions
#### State machine
The main purpose is to execute state machine transitions. This state machine is under development, but the main objective is to enable and disable the interfaces in function of the current state.

A long term objective is to develop an efficient power  management of the MuBA nodes. This will allow to have an stand-alone analyzer, logging data into a SD card or USB pendrive and powering the MuBA node by batteries.

#### Special actions
In all complex systems, there are special actions that help to the application to configure properly the element parameters. The operation protocol is though to execute function like:
 * **Scan process**. This scan will give a different address to each MuBA node connected at the same network automatically.
 * **Configuration process**. A MuBA node will be able to get all the dictionary information of other MuBA node at once and without external information such as EDS files.

### Frame
The frame is fited into the data field of a transfer protocol and is composed by a header and a command field:

| New state | Destination interface                     |
| --------- | ----------------------------------------- |
| 1 byte    | 1 byte                                    | 

 * **New state**. Contains the new state that the node/interface must reach.
 * **Destination interface**. Indicates the destination state machine: interface state machine or MuBA node interface state machine.

### Operation
There is a single operation. However, this command manage two kind of state machines:
 * **Bus/Interface state machine**. These state machines are described into the [Bus / interface description](bus-interface)
 * **MuBA Node state machine**. This state machine is under development. 

A MuBA state machine request is done putting a 0xFF value into the destination interface.

### [Top section](MuBA-protocols)
### [Go home](home)