Some modems include also a router, so it is not possible to separately restart the router and the modem. They must be restarted together and there is no other (second) device. The box can be configured to control only one device. This can be done by adding the following line to CONFIG.TXT file:<br/><br/>

SingleDevice=true<br/><br/>

This will remove the Modem from the UI and from every other place that the modem is mentioned (e.g., recovery history reports). The default value for SingleDevice in false. So if it is ommited from CONFIG.TXT file, its actual value is false.<br/><br/>

The device name can also be modified. The default device name is "Router". Changing the name can be done by adding the following line to CONFIG.TXT file:<br/><br/>

DeviceName=Access Point<br/><br/>

This will rename the device name to "Access Point". Do not add quotes to the configuration line. The default value for DeviceName is Router. So if it is ommited from CONFIG.TXT file its actual value is Router.