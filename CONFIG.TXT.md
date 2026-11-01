File CONFIG.TXT resides in the root directory of the micro SD card. Various values of the software can be set by editing the content of this file. After changing the content of CONFIG.TXT the new values take in effect only after rebooting the device. The content of the file is in the following format:

[Value Name]=[Value]

The value is everything that follows the '=' (equal sign), including spaces and any other characters until the new line character '\n'. '\r' characters are ignored.

A line starting with ; at column 0 is considered as a comment line.

The default value of a variable is used in case the variable is omitted from the file.

It is possible to download CONFIG.TXT file using the [Files Page](https://github.com/boazf/IWG/wiki/Files-Page). Edit the file as necessary. Save the changes. Upload the modified file to the same location using the Files Page. Then reboot the device from the System tab of the [Settings Page](https://github.com/boazf/IWG/wiki/Settings-Page)

The content of the file is as follows:

<table>
    <thead>
        <td style="width: 12%"><h4>Value Name</h4></td>
        <td style="width: 8%"><h4>Units</h4></td>
        <td style="width: 12%"><h4>Default Value</h4></td>
        <td style="width: 40%"><h4>Functionality</h4></td>
        <td style="width: 30%"><h4>Comment</h4></td>
    </thead>
    <tbody>
    <tr>
        <td>TimeServer</td>
        <td>String</td>
        <td>time.nist.gov</td>
        <td>The DNS name of a time server. This server is used during initialization to retrieve the current time. The server is queried using NTP.</td>
        <td></td>
    </tr>
    <tr>
        <td>TimeZone</td>
        <td>Minutes</td>
        <td>0</td>
        <td>The difference of the local time zone from GMT in minutes. A negative number is used for time zones that are west to GMT and a positive number for time zones that are east to GMT.</td>
        <td></td>
    </tr>
    <tr>
        <td>DST</td>
        <td>Minutes</td>
        <td>0</td>
        <td>The number of minutes to add to the local time during daylight saving time.</td>
        <td>Daylight saving time is set to ON or OFF in the Advanced Settings page.</td>
    </tr>
    <tr>
        <td>DNSAvailTimeSec</td>
        <td>Seconds</td>
        <td>300</td>
        <td>During initialization the code is waiting for DNS queries to succeed. The queried addresses are the addresses set in the Basic Settings page. If DNS queries did not succeed during this time the code will finish initialization and will start recovery cycles.</td>
        <td></td>
    </tr>
    <tr>
        <td>MACAddress</td>
        <td>MAC Address</td>
        <td>
            <ul>
                <li><b>Wired</b>: 00-AA-BB-CC-DE-02</li>
                <li><b>WiFi</b>: 00-00-00-00-00-00</li>
            </ul>
        </td>
        <td>
            <ul>
                <li><b>Wired</b>: the wired Ethernet adapter can be assigned with a MAC address. This MAC address can then be used to assign a static IP address to the device by the router.</li>
                <li><b>WiFi</b>: used to make the device connect to a specific access point by its MAC address. If the default value is used, the device will connect to an arbitrary access point. If there is only one access point (router) then this is not important. But if there are several access points, then it is important that each device will connect to a specific access point in order to specifically monitor and recover it.</li> 
            </ul>
        </td>
        <td>Different functionality in case of wired ethernet and WiFi.</td>
    </tr>
    <tr>
        <td>RouterInitTimeSec</td>
        <td>Seconds</td>
        <td>10</td>
        <td>It was observed that some routers when started together with the device may assign a bad IP address to the device if the wired Ethernet is initialized very soon after the router was started. So this value sets the time to wait from starting the device until the wired Ethernet adapter is initialized.</td>
        <td>Valid only in wired Ethernet adapter.</td>
    </tr>
    <tr>
        <td>TimeUpdatePeriodMin</td>
        <td>Minutes</td>
        <td>20</td>
        <td>The device repeatedly queries the time server to compensate for time skews. This value sets the time between queries.</td>
        <td>Valid only in wired Ethernet adapter. When WiFi is used the time library is doing it according to logic implemented in it.</td>
    </tr>
    <tr>
        <td>IP</td>
        <td>IP Address</td>
        <td>0.0.0.0</td>
        <td>The IP address to assign to the device . If set to 0.0.0.0 the router will assign the address. The address assigned by the router may vary from time to time and so it will be difficult to realize which address the device is assign with in order to access its HTML interface. So in case using the router for assigning the IP address it is advisable to configure the router to assign a static address.</td>
        <td>In case this value is other than 0.0.0.0, gateway and subnet parameters must also be set with valid values.</td>
    </tr>
    <tr>
        <td>Gateway</td>
        <td>IP Address</td>
        <td>0.0.0.0</td>
        <td>The IP address of the Internet gateway. This is usually the IP address of the router.</td>
        <td>Must have a valid address in case IP address is set other than 0.0.0.0, otherwise the IP address is ignored and the router will assign an IP address to the device.</td>
    </tr>
    <tr>
        <td>Subnet</td>
        <td>Subnet mask</td>
        <td>0.0.0.0</td>
        <td>This is the subnet mask value. Usually it is set to 255.255.255.0</td>
        <td>Must have a valid value in case IP address is set other than 0.0.0.0, otherwise the IP address is ignored and the router will assign an IP address to the device.</td>
    </tr>
    <tr>
        <td>ModemRelay</td>
        <td>GPIO Pin Number</td>
        <td>26</td>
        <td>The GPIO pin number for switching the modem power.</td>
        <td>This must be 26 if the proposed PCB is used. Ignored in case of single device configuration (see below).</td>
    </tr>
    <tr>
        <td>RouterRelay</td>
        <td>GPIO Pin Number</td>
        <td>25</td>
        <td>The GPIO pin number for switching the router power.</td>
        <td>This must be 25 if the proposed PCB is used.</td>
    </tr>
    <tr>
        <td>SingleDevice</td>
        <td>Boolean</td>
        <td>false</td>
        <td>The device can be configured to recover only one device. This is done by setting the value to true.</td>
        <td>For more information about this configuration see <a href=https://github.com/boazf/IWG/wiki/Controlling-a-Single-Device>Controlling a Single Device</a> wiki page</td>
    </tr>
    <tr>
        <td>DeviceName</td>
        <td>String</td>
        <td>Router</td>
        <td>It is possible to rename the Router with a different name such as Access Point or anything else. This was mainly done for the case of single device configuration, but it can be used regardless.</td>
        <td></td>
    </tr>
    <tr>
        <td>SkipRouterTime</td>
        <td>Seconds</td>
        <td>3600</td>
        <td>The recovery logic is set so usually router recovery is first attempted and if connectivity is not resumed then modem recovery is attempted. This logic is modified to attempt modem recovery first if connectivity is lost sooner than this configuration value after a successful router recovery. This is done in order to overcome the situation where router recovery resumes Internet connectivity for a short time and then connectivity is lost again and only modem recovery can resume connectivity for longer time.</td>
        <td></td>
    </tr>
    <tr>
        <td>SSID</td>
        <td>String</td>
        <td></td>
        <td>The WiFi SSID to connect to.</td>
        <td>Only valid when WiFi is used.</td>
    </tr>
    <tr>
        <td>Password</td>
        <td>String</td>
        <td></td>
        <td>The password to use for connecting to the WiFi.</td>
        <td>Only valid when WiFi is used.</td>
    </tr>
    <tr>
        <td>HardResetPeriodDays</td>
        <td>Days</td>
        <td>3</td>
        <td>Number of days between hard resets.</td>
        <td>The valid values are 1 to 45. If the value is set outside this range, hard reset is disabled</td>
    </tr>
    <tr>
        <td>HardResetTime</td>
        <td>Time (hh:mm)</td>
        <td>3:00</td>
        <td>The time when to initiate hard reset.</td>
        <td>The time is always in 24 hours format.</td>
    </tr>
    <tr>
        <td>OTAServer</td>
        <td>String</td>
        <td>OTADRIVE.COM</td>
        <td>The name of the OTA server that is used for firmware upgrades.</td>
        <td></td>
    </tr>
    <tr>
        <td>OTAWiFiApiKey</td>
        <td>String</td>
        <td></td>
        <td>The OTA API key for updating WiFi firmware.</td>
        <td>The default is empty string. Only valid with WiFi configuration.</td>
    </tr>
    <tr>
        <td>OTAWiredApiKey</td>
        <td>String</td>
        <td></td>
        <td>The OTA API key for updating wired firmware.</td>
        <td>The default is empty string. Only valid with wired configuration.</td>
    </tr>
    <tr>
        <td>HostName</td>
        <td>String</td>
        <td></td>
        <td>Assigns a network name to the device, so that it is possible to access the web interface using this network name and adding .local suffix. That is, if the assigned name is InternetRecoveryBox, then the web interface can be accessed by specifying http://InternetRecoveryBox.local</td>
        <td>If this configuration variable remains unset, this feature is disabled. Keep in mind that when enabling this feature in the wired version, one out of the eight sockets is constantly kept open. This leaves only seven sockets available for the rest of the device. This may cause problems.</td>
    </tr>
    <tr>
        <td>GWReconnectTimeSec</td>
        <td>Long</td>
        <td>60</td>
        <td>After disconnecting and reconnecting the router, it is expected that communication with the router will resume within this number of seconds.
        If communication is not resumed within the specified period, the box will perform hard reset and will restart. Hard reset does not disconnect
        power from the router or the modem.</td>
    </tr>
    </tbody>
</table>