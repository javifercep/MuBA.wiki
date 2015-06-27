## MuBA dictionary

The MuBA Dictionary contains a set of registers that allows to the MuBA Node to configure its parameters to get the desired functionality. A register in this diciontary is composed by:
 * **Register index**. Position of hte register in the dictionary
 * **Register access**. Register may be: ReadWrite, Rean Only or Write Only
 * **Register type**. Register may be interpreted as UNSIGNED or SIGNED and as a CHAR or BINARY
 * **Register size**. Size of the register
 * **Register description**. Includes a short string with the meaning of the register. 
 * **Register data**. Value of the register.

### Dictionary organitzation
 * **0x0100 - 0x01FF** Identification registers
 * **0x0A00 - 0x0AFF** State machine registers
 * **0x0F00 - 0x0FFF** Network identification registers
 * **0x1000 - 0x1FFF** Interface 0 registers
 * **0x2000 - 0x2FFF** Interface 1 registers
 * **0x3000 - 0x3FFF** Interface 2 registers
 * **0x4000 - 0x4FFF** Interface 3 registers
 * **0x5000 - 0x5FFF** Interface 4 registers
 * **0x6000 - 0x6FFF** Interface 5 registers
 * **0x7000 - 0x7FFF** Interface 6 registers
 * **0x8000 - 0x8FFF** Interface 7 registers
 * **0x8000 - 0x8FFF** Interface 7 registers
 * **0xA000 - 0xAFFF** Device registers
 * **0xF000 - 0xFFFF** Special registers

### Current dictionary object

| Index  | Description      | Size | Access      | Type          | Default value |
| ------ | ---------------- | ---- | ----------- | ------------- | ------------- |
| 0x0100 | Device name      | 11   | Read only   | unsigned char | Noodleboard   |
| 0x0A00 | Actual state     | 1    | Read only   | unsigned      | 0             |
| 0x0A01 | Requested state  | 1    | Read only   | unsigned      | 0             |
| 0x0F00 | Device ID        | 1    | Full access | unsigned      | 10            |
| 0x0F10 | Device Inerfaces | 1    | Read only   | unsigned      | 3             |
| 0x1000 | Interface 0      | 1    | Read only   | unsigned      | 0             |
| 0x1001 | Interface ID     | 3    | Read only   | unsigned char | USB           |
| 0x1002 | Interface Link   | 1    | Full access | unsigned      | 1             |
| 0x1003 | Interface Type   | 1    | Full access | unsigned      | 0             |
| 0x1004 | Interface State  | 1    | Read only   | unsigned      | 0             |
| 0x1200 | PHDL Fields      | 1    | Read only   | unsigned      | 0             |
| 0x1201 | Field 0          | 1    | Read only   | unsigned      | 0             |
| 0x1202 | Field 1          | 1    | Read only   | unsigned      | 0             |
| 0x1203 | Field 2          | 1    | Read only   | unsigned      | 0             |
| 0x1204 | Field 3          | 1    | Read only   | unsigned      | 0             |
| 0x1205 | Field 4          | 1    | Read only   | unsigned      | 0             |
| 0x1206 | Field 5          | 1    | Read only   | unsigned      | 0             |
| 0x1207 | Field 6          | 1    | Read only   | unsigned      | 0             |
| 0x1208 | Field 7          | 1    | Read only   | unsigned      | 0             |
| 0x1209 | Field 8          | 1    | Read only   | unsigned      | 0             |
| 0x1300 | PHDL Parameters  | 1    | Full access | unsigned      | 0             |
| 0x1600 | Protocol fields  | 1    | Full access | unsigned      | 0             |
| 0x1601 | Field 0          | 1    | Full access | unsigned      | 0             |
| 0x1602 | Field 1          | 1    | Full access | unsigned      | 0             |
| 0x1603 | Field 2          | 1    | Full access | unsigned      | 0             |
| 0x1604 | Field 3          | 1    | Full access | unsigned      | 0             |
| 0x1605 | Field 4          | 1    | Full access | unsigned      | 0             |
| 0x1606 | Field 5          | 1    | Full access | unsigned      | 0             |
| 0x1607 | Field 6          | 1    | Full access | unsigned      | 0             |
| 0x1608 | Field 7          | 1    | Full access | unsigned      | 0             |
| 0x1609 | Field 8          | 1    | Full access | unsigned      | 0             |
| 0x160A | Field 9          | 1    | Full access | unsigned      | 0             |
| 0x160B | Field 10         | 1    | Full access | unsigned      | 0             |
| 0x160C | Field 11         | 1    | Full access | unsigned      | 0             |
| 0x160D | Field 12         | 1    | Full access | unsigned      | 0             |
| 0x160E | Field 13         | 1    | Full access | unsigned      | 0             |
| 0x160F | Field 14         | 1    | Full access | unsigned      | 0             |
| 0x1610 | Field 15         | 1    | Full access | unsigned      | 0             |
| 0x1700 | Frame detection  | 1    | Full access | unsigned      | 0             |
| 0x1701 | Field detection  | 1    | Full access | unsigned      | 0             |
| 0x1710 | Global Timeout   | 1    | Full access | unsigned      | 0             |
| 0x1711 | Decoding Timeout | 1    | Full access | unsigned      | 0             |
| 0x1720 | Detection field  | 1    | Full access | unsigned      | 0             |
| 0x1730 | Size field       | 1    | Full access | unsigned      | 0             |
| 0x1740 | Split value      | 1    | Full access | unsigned      | 0             |
| 0xA000 | Board LEDS       | 1    | Full access | unsigned      | 0             |
| 0xFFFF | Reset            | 1    | Write only  | unsigned      | 0             |

### [Go home](home)