Some modems include also a router, so it is not possible to separately restart the router and the modem. They must be restarted together and there is no other (second) device. The box can be configured to control only one device. This can be done by adding the following line to CONFIG.TXT file:

SingleDevice=true

This will remove the Modem from the UI and from every other place that the modem is mentioned (e.g., recovery history reports). The default value for SingleDevice in false. So if it is omitted from CONFIG.TXT file, its actual value is false.

The device name can also be modified. The default device name is "Router". Changing the name can be done by adding the following line to CONFIG.TXT file:

DeviceName=Access Point

This will rename the device name to "Access Point". Do not add quotes to the configuration line. The default value for DeviceName is Router. So if it is omitted from CONFIG.TXT file its actual value is Router.

When using a single device, it is not necessary to mount all that controlls the second device. However, if you want to use a three pins connector for the main power (CN1), then you should mount all the components for switching the modem: R5-R8, C3, U6, Q2. Then change the RouterRelay configuration parameter in CONFIG.TXT to 25. This way the router logic in the software will actually control the modem part of the electrical circuit. the components that control the router are R1-R4, C2, U5, Q1. They can be omitted in the PCB.