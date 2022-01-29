Electric diagram and PCB design can be found here: [Main board](https://oshwlab.com/boazf/arduino-internet-recovery-box-v5_copy_copy)<br/>
The switchboard electric diagram and PCB cab be found here: [Switchboard](https://oshwlab.com/boazf/switch-board-v3)<br/>

Instead of a PCB it is possible to use a development board (e.g., [ESP32-DevkitC-V4](https://www.aliexpress.com/item/1005001838731651.html?spm=a2g0o.productlist.0.0.79d66a97wmxMAc&algo_pvid=bdee5f67-1198-4041-a958-eb29558d5ad3&algo_exp_id=bdee5f67-1198-4041-a958-eb29558d5ad3-7&pdp_ext_f=%7B%22sku_id%22%3A%2212000017806005764%22%7D)) and wire GPIO pins 26, 25 to a relay board in order to switch the mains power supply to the router and modem. It is recommended to use solid state relays as it has less or no surge impact on other electronics. It was found that the wired Ethernet adapter (USR-ES1) is very sensitive to surges. Also the micro SD adapter and optionally the ethernet adapter should of course also be wired to the development board according to the electrical diagram. Most of the prototypes of this project were based on the ESP32-DevkitC-V4 with wiring. A PCB makes it possible to use a smaller box.

It is possible to build the project without the manual control switchboard and control the device only using the HTML interface. If you choose not to have the manual control switchboard, you should still wire the four pullup resistors R5-R8 of the switchboard. Otherwise without making the necessary modifications to the software, the software will go berserk.

**Note:** The images are of a previous version. The current version is very similar to the previous version. The difference is that the router and modem connection points in CN1 are swapped. Also the modem and router indicators connectors are swapped.
***
Non-assembled PCBs:<br/>
![Non-assembled PCBs](https://github.com/boazf/IWG/blob/master/images/IMG_8469.jpg)<br/>
![Non-assembled PCBs](https://github.com/boazf/IWG/blob/master/images/IMG_8843.png)<br/>

***
Assembled main PCB:<br/>
![Assembled PCB1](https://github.com/boazf/IWG/blob/master/images/IMG_8840.png)<br/>
![Assembled PCB2](https://github.com/boazf/IWG/blob/master/images/IMG_8842.png)<br/>

***
Assembled switchboard:<br/>
![Assembled switchboard](https://github.com/boazf/IWG/blob/master/images/IMG_8470.JPG)<br/>

***
