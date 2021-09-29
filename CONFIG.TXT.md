File CONFIG.TXT resides in the root directory of the micro SD card. Various values of the software can be set by editing the content of this file. After changing the content of CONFIG.TXT the new values take in effect only after rebooting the box. The content of the file is in the following format:

[Value Name]=[Value]

The value is everything that follows the '=' (equal sign), including spaces and any other characters until the new line character '\n'. '\r' characters are ignored.

The default value of a variable is used in case the variable is omitted from the file.

The content of the file is as follows:

<table>
    <theadz>
        <td><h4>Value Name</h4></td>
        <td><h4>Units</h4></td>
        <td><h4>Default Value</h4></td>
        <td><h4>Functionality</h4></td>
        <td><h4>Comment</h4></td>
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
        <td>00-AA-BB-CC-DE-02</td>
        <td>The wired Ethernet adapter can be set with a MAC address. This MAC address can then be used to assign a static IP address to the box by the router.</td>
        <td>Valid only in wired Ethernet adapter.</td>
    </tr>
    <tr>
        <td>RouterInitTimeSec</td>
        <td>Seconds</td>
        <td>10</td>
        <td>It was observed that some routers when started together with the box may assign a bad IP address to the box if the wired Ethernet is initialized very soon after the router was started. So this value sets the time to wait from starting the box until the wired Ethernet adapter is initialized.</td>
        <td>Valid only in wired Ethernet adapter.</td>
    </tr>
    <tr>
        <td>TimeUpdatePriodMin</td>
        <td>Minutes</td>
        <td>20</td>
        <td>The box repeatedly queries the time server to compensate for time skews. This value sets the time between queries.</td>
        <td>Valid only in wired Ethernet adapter. When WiFi is used the time library is doing it according to logic implemented in it.</td>
    </tr>
    <tr>
        <td>IP</td>
        <td>IP Address</td>
        <td>0.0.0.0</td>
        <td>The IP address to assign to the box. If set to 0.0.0.0 the router will assign the address. The address assigned by the router may vary from time to time and so it will be difficult to realize which address the box is assign with in order to access its HTML interface. So in case using the router for assigning the IP address it is advisable to configure the router to assign a static address.</td>
        <td></td>
    </tr>
    <tr>
        <td>Gateway</td>
        <td>IP Address</td>
        <td>0.0.0.0</td>
        <td>The IP address of the Internet gateway. This is usually the IP address of the router.</td>
        <td>Must have a valid address in case IP address is set other than 0.0.0.0, otherwise the IP address is ignored and the router will assign an IP address to the box.</td>
    </tr>
    <tr>
        <td>Subnet</td>
        <td>Subnet mask</td>
        <td>0.0.0.0</td>
        <td>This is the subnet mask value. Usually it is set to 255.255.255.0</td>
        <td>Must have a valid value in case IP address is set other than 0.0.0.0, otherwise the IP address is ignored and the router will assign an IP address to the box.</td>
    </tr>
    <tr>
        <td>ModemRelay</td>
        <td>GPIO Number</td>
        <td>0</td>
        <td>The GPIO number for switching the modem power. This must be 25.</td>
        <td>Ignored in case of single device configuration (see below).</td>
    </tr>
    <tr>
        <td>RouterRelay</td>
        <td>GPIO Number</td>
        <td>0</td>
        <td>The GPIO number for switching the router power. This must be 26 in non single device configuration. Or it can be either 25 or 26 in case of a single device configuration (see below).</td>
        <td></td>
    </tr>
    <tr>
        <td>SingleDevice</td>
        <td>Boolean</td>
        <td>false</td>
        <td>The box can be configured to recover only one device. This is done by setting the value to true.</td>
        <td>For more information about this configuration see "Using the Box with a Single Device" wiki page</td>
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
        <td>The recovery logic is set so usually router recovery is first attempted and if connectivity is not resumed then modem recovery is attempted. This logic is modified to attempt modem recovery first if connectivity is lost sooner than this configuration value after a successful router recovery. This is done in order to overcome the situation where router recovery resumes Internet connectivity for a short time and then connectivity is lost again and only modem recovery can resume connectivity for a longer time.</td>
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
    </tbody>
</table>