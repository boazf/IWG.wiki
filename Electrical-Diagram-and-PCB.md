Electric diagram and PCB design can be found here: [Main board](https://oshwlab.com/boazf/arduino-internet-recovery-box-v5)<br/>
The switchboard electric diagram and PCB cab be found here: [Switchboard](https://oshwlab.com/boazf/switch-board-v3)<br/>

Instead of a PCB it is possible to use a development board (e.g., ESP32-DevkitC-V4) and wire GPIO pins 26, 25 to a relay board in order to switch the mains power supply to the router and modem. It is recommended to use solid state relays as it has less or no surge impact on other electronics. It was found that the wired Ethernet adapter (USR-ES1) is very sensitive to surges. Also the micro SD adapter and optionally the ethernet adapter should of course also be wired to the development board according to the electrical diagram. Most of the prototypes of this project were based on the ESP32-DevkitC-V4 with wiring. A PCB makes it possible to use a smaller box.

**Note:** The images are of a previous version. The current version is very similar to the previous version. The difference is that the router and modem connection points in CN1 are swapped. Also the modem and router indicators connectors are swapped.
***
Non-assembled PCBs:<br/>
![Non-assembled PCBs](https://github.com/boazf/IWG/blob/master/images/IMG_8469.jpg)<br/>

***
Assembled main PCB:<br/>
![Assembled PCB1](https://github.com/boazf/IWG/blob/master/images/PCB1.jpg)<br/>
![Assembled PCB2](https://github.com/boazf/IWG/blob/master/images/PCB2.jpg)<br/>

***
Assembled switchboard:<br/>
![Assembled switchboard](https://github.com/boazf/IWG/blob/master/images/IMG_8470.JPG)<br/>

***
