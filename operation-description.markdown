## Operation description
From top to bottom, a MuBA Node has three main tasks running after power on (or execution).
 * **Bus application task**. Is the responsible of all the interfaces management. Is connected to the MuBA application task.
 * **MuBA application task**. Is waiting for frames from the Bus application task to process them and return them back to the appropiated interface.
 * **Device application task**. Is an independent task that offers additional functionalities. For example, the Noodleboard has a heartbeat LED to show the status of the device.

These tasks could be executed in two ways:
 * Based on a OS
 * Based on a super-loop structure
The mode depends on the platform. Some platforms do not support OS or a MuBA node could need a specific performance that cannot be reach using an OS.

Current implementation supports two OS/threads:
 * [Noodleboard](https://gitlab.euridies.com/javi/Noodleboard) supports [RTX RTOS](http://www.keil.com/pack/doc/CMSIS/RTX/html/index.html) from Keil.
 * Windows node is based on pthreads (cygwin).

The next subsections explain how the threads are managed by the appliation.

### Bus application task
The Bus application task is composed by two threads for each active interface in the system. One thread reads from the interface and writes to the MuBA task using a OS queue, and the other thread reads from the MuBA task queue and writes into the interface.
The activation and deactivation of the Bus threads are managed by the MuBA task. However, at least one interface must be active always to be able to get commands from other MuBA node.
On the other hand, these threads are the responsible to cast the frame from the interface into a MuBA frame.

### MuBA application task
The MuBA application task is composed by an unique thread that is waiting for data from the bus threads. Once a data is received, it is processed and sent to the appropiate interface queue.

The next diagram shows a MuBA node example. The node is composed by 2 interfaces: USB and USART.

![ApplicationLayer](http://gitlab.euridies.com/javi/MuBA/uploads/d36c097e984553c1122ef5d837c1d8be/ApplicationLayer.png)

A detailed description of the lower layers of these three main tasks is located in the next section.
## Next section
 * []()

## Parent link
* [MuBA Node](MuBA-node)
