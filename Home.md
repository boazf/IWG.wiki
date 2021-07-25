# Arduino Internet Recovery Box

This project is intended to run on ESP32 with SD card reader and optionally a wired ethernet adapter. The code is developed using PlatformIO in visual studio code.

What it does is basically continuously ping a server on the internet and optionally a local address on the LAN. If ping fails, it switches the router power to off and then on after several seconds. Then it waits for internet connectivity to resume. If internet connectivity is not resumed after some time, it switches the modem power to off and then on after several seconds. Then it waits for internet connectivity to resume. If internet connectivity is not resume, it goes again through the recovery attempt cycles until internet connectivity resumes, or maximum recovery cycles exceeded.

There are quite a few configurable parameters to this software, like name of server on the internet to ping, an optional alternative internet server to ping if the ping to the first server failed. Also the time for power disconnect and waiting time for connection to resume are configurable and more.

There is also an implementation of a web (HTML) site that is used as a human interface for monitoring, controlling and configuring the software. The web site also has a page for reporting recoveries history.

The files in the SD directory should be (tree) copied to an SD card and be placed in the SD card reader.

Edit the content of file config.txt on the SD card. The content is pretty much self-explanatory. The TimeServer parameter is used for setting the server name used for getting the current GMT time using NTP protocol. The TimeZone parameter is used to set the local time. The value is in minutes and can also be negative. DST is number of minutes to add to the time during daylight saving time. Then there are parameters for setting Ethernet. The code uses static IP address so the site address is always the same. Then you can also set the pin numbers for switching the router and modem power using relays.

The project is designed so that it is possible to connect to the LAN using the ESP32's WiFi, or using a wired Ethernet adapter. In case WiFi is used, then the configuration file should also contain the SSID and password to connect to the LAN.

There are also four pushbuttons with an LED in each of them. the pushbuttons are used to initiate connectivity checks and recovery cycles manually. The LEDs are used to report the status of the box, such as normal status when imternet is available, or whether a recovery cycle is on-going.

The application is running a state machine that starts in a state where it tests the connectivity by sending ping messages to configurable addresses. If it finds that the connectivity is OK it waits a configurable time an then test connectivity again and so on. If connectivity is lost, it starts a recovery cycle. First it turns off the power to the router waits a configurable time and turns on the router power. Then it waits a configurable time for the connectivity to resume. While it waits for the connectivity to resume it continuously sends ping messages to the configured addresses. If connectivity is resumed within the configured time, it returns to the first state. If connectivity was not resumed, it turns off the modem power waits a configurable time and turns on the modem power. Then it waits a configurable time for the connectivity to resume. If connectivity was resumed, it goes to the first state. Else it starts a new router recovery. This can go on forever, until connectivity is resumed, or a configurable maximum number of recovery cycles.

The recovery control module that is internally implemented by a state machine (described above) that exports observer objects that triggers events upon changes in recovery states. One observer is updating the HTML user interface. A second observer is triggering another state machine that generate history information about previous recoveries. A third observer is updating the LEDs on the box panel.
