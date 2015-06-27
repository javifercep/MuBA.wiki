## Bus/Protocol interface
As it is mentioned in the [Operation description](Operation-description) section, there are two bus threads for interface that are pointing to this one. All pair of threads are instances of a "template" threads, it means that threads do not know nothing about the interface where they are pointing. This avoid to develop different threads for each interface.
Each pair of threads receives an identification parameter by argument when they are created. This argument indicates the index of a Bus structure array, where the thread have access to the related interface.
This Bus structure array is a variable that comes from the Bus API that offers an homogeneous structure for all the interfaces in the system.

### Bus API
This API has two main componentes:
 * The status of each interface
 * An homogeneus structure for all interfaces to simplify the thread access ot the interface.

#### Interface state machine
An interface may be in one of the next states:
 * *STOP*. The interface is disabled and there is no active threads pointing to it.
 * *INACTIVE*. The interface is enabled and waiting for a connection. Only the read thread is enabled.
 * *ACTIVE*. The interface is enabled and both threads are working.

The application only can enable or disable the interface. If a enable command is reveived, the interface goes from STOP to INACTIVE state, and once the connection with the linked device is done, the interface is set into the ACTIVE state automatically.

![InterfaceStateMachine](http://gitlab.euridies.com/javi/MuBA/uploads/2c269a18a0c2fd66e4601649c01c96b6/InterfaceStateMachine.png)

#### Bus structure
This structure must be used by all the interfaces in this project. It doesn't matters if a driver stack is used or the interface is implemented directly with the MCU registers. At the end, the next function must be available in an interface API:
``` c
int32_t Init(void). /* Initializes the interface. */
int32_t DeInit(void). /* Deinitializes the interface. */
uint32_t DataAvailable(void). /* Check how many frames are available. */
uint32_t SizeDataAvailable(void). /* Check the size of the first available frame. */
uint32_t Read(uint8_t *data, uint32_t size). /* Read data from the interface. */
uint32_t Write(uint8_t *data, uint32_t size). /* Write data to the interface. */
int32_t Configuration(uint16_t param, void *arg)./* Configures the interface. This function is called by the Configuration protocol. */
```
Further information will be available in the Doxygen documentation (In process).

### [Next section](MuBA-library)
### [Go home](home)