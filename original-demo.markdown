## Original concept
The idea of this project was born at the end of the 2013 and was my final career project. The first objective was to analyze the viability of the solution. This solution is very different (this is a first approximation) to the current implementation, but both shares the same concept.

### Elements in the demo
* **PC demo GUI**
* **[Tibuboard](https://github.com/javifercep/TibuBoard) + [Chiliboard](https://gitlab.euridies.com/javi/Chiliboard)**
* **[Noddleboard](https://gitlab.euridies.com/javi/Noodleboard) + [Chiliboard](https://gitlab.euridies.com/javi/Chiliboard)**
* **[Noddleboard](https://gitlab.euridies.com/javi/Noodleboard) + [Curryboard](https://gitlab.euridies.com/javi/Curryboard)**

![ComboTibuBoard_Chiliboard_Noodleboard_Curryboard](http://gitlab.euridies.com/javi/MuBA/uploads/5df187031b470662fa41557463b1cfdc/ComboTibuBoard_Chiliboard_Noodleboard_Curryboard.JPG)

### Connection
![DemoConnection1](http://gitlab.euridies.com/javi/MuBA/uploads/588ae0be067def37016d71ec7c7248b5/DemoConnection1.png)

### What am I seeing in the demo?
This demo demonstrate the capability of the firmware to transfer different message formats. The Tibuboard + Chiliboard works like a CAN frame generator and the Noodleboard + Chiliboard as a MuBA node. The Curryboard + Noodleboard simulates UART messages. Both Noodleboards have the same firmware and don't know nothing about the connected interface. They use the configuration parameters to adapt the different messages.
In this demos still didn't exist the MuBA node for windows. The USB is a VCP and the pc application is connected directly to the COM port.

### Demo link
The next link point to a very boring video. It demonstrates my inability to develop beautiful GUI, interesting videos but demonstrates the capability of the MuBA solution. 
[Link](https://youtu.be/_oatUvIvPpk)

### [Next section](transfer-demo)
### [Go home](home)
