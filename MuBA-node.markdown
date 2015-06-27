## MuBA node
The main objective of a MuBA node is to transfer data from one interface to other. Therefore, a MuBA node is composed at least by two interfaces to work like a gateway. Furthermore, a MuBA node has to be able to add enough information to the network to analyze the frames and to cast them from one protocol to other. The MuBA library is the responsible of this task. Finally, a MuBA node may execute a special function, like switching on a LED, in front of an specific event. A specific hardware is needed for this purpose.
 
Therefore, a MuBA node is composed by three main elements:
* **Bus/Protocol Interfaces**. Contains the libraries and functions needed to access to the physical interface. For example, for the Noodleboard firmware, the [MDK middleware](http://www2.keil.com/mdk5/middleware/) and the [CMSIS Driver](http://www.keil.com/pack/doc/CMSIS/Driver/html/index.html) (Keil) are used to get access to the USB, SPI, USART and CAN interfaces.
* **Multi-Bus Analyzer library**. Contains a set of protocols that allows to convert a frame read from any interface into a common "protocol" to propagate the message through the network. This protocol is used by the PC too, who is going to analyze the messages in the network or/and generate frames to simulate a device, such as a battery in a Battery Management System (BMS).
* **Device support**. Contains the specific device functionalities, if applies. This element is not used in a windows PC, but is mandatory for a [Noodleboard](https://gitlab.euridies.com/javi/Noodleboard) which has a pin expansion header in Arduino form-factor for additional functionalities.

*Detailed information about the iteraction of this modules is found in the section: Operation description.*

The next diagram shows a functional description of the modules described above:

![FunctionalDiagram](http://gitlab.euridies.com/javi/MuBA/uploads/fae1b23eaacf6f9995fcfb0b9e3b8bbe/FunctionalDiagram.png)

These three elements are divided into layers to get a modular solution for a faster development:
 * **Physical and data link layer**. This layer is platform dependent and contains the platform libraries, hardware APIs, etc. This layer is the only one that should be modified if a new protocol is added into the project.
 * **Middle layer**. Contains no platform dependent libraries and modules like buffers support or the MuBA library.
 * **Application layer**. Contains the system functionality. This layer is OS dependent.

The next picture shows the relationship between mentioned layers and modules :

![MBA_Library](http://gitlab.euridies.com/javi/MuBA/uploads/76d7e43926f5cd147dd9235b43e63e98/MBA_Library.png)

### [Go home](home)