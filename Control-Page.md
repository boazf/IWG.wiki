The main page of the web application is the control page:

<kbd>
<img alt="Control Page" src="https://github.com/boazf/IWG/blob/master/images/ControlPageScreenShot.png" />
</kbd><br/>
Using this page, you can manually initiate a **router** or **modem recovery cycle**.

The page displays the time elapsed since the last recovery in the following format:

`days.hours:minutes:seconds`

The application automatically checks Internet connectivity at regular intervals of a few minutes. The interval is configurable.

If you suspect a connectivity problem and do not want to wait for the next automatic check, press the **Check Connectivity** button. The application will immediately check the connection and, if necessary, automatically start the appropriate recovery cycle.

While a recovery cycle is in progress, the page displays the **current recovery state**. The display is automatically updated as the recovery progresses through its different phases and again when connectivity is restored.

### System Information

The bottom section of the **Control** page displays general information about the IWG device and its current configuration:

- **Version** – The version number of the firmware currently running on the device.
- **Build** – Identifies the firmware build and communication interface. For example, `Release/Wired` indicates a release build using a wired Ethernet connection.
- **IP** – The IP address currently assigned to the IWG device on the local network.
- **MAC** – The unique MAC address of the IWG network interface.
- **Time** – The current date and time as maintained by the IWG device. This can be useful for verifying that the device clock has been synchronized correctly.

This information is particularly useful for identifying the device, checking its network configuration, and troubleshooting communication or configuration problems.

### Recovery
The following screenshot shows the page during a router recovery cycle, while power to the router is disconnected.
<kbd>
<img alt="Router Recovery" src="https://github.com/boazf/IWG/blob/master/images/RouterRecoveryScreenshot.png" />
</kbd><br/>

After a few seconds when router power is turned on, the switch state is set to on too. When recovery is on going, all screen controls are disabled.

The way that the screen is updated is using HTTP event-stream communications. This way the server (Arduino) is updating the client (the browser) whenever there is a change in the state. This holds a TCP socket opened during the entire time that the client is present. This limits the number of clients that can simultaneously be connected since the number of sockets is limited. Especially in case of Ethernet Shield is used.

The following video clip demonstrates a complete **recovery cycle**. The process starts when the **Check Connectivity** button is clicked. Connectivity is checked for several seconds, after which the system determines that no connection is available. The router recovery process then begins. Power to the router is disconnected, and the status line is updated accordingly. After a short delay, power is restored to the router. The system continues monitoring connectivity until the connection is re-established, at which point the status line is updated to indicate successful recovery. From the moment the **Check Connectivity** button is clicked until the recovery cycle is complete, the screen is dimmed and all controls are disabled. This prevents the user from performing any action that could interfere with the recovery process.

[![Recovery Cycle demonstration](https://img.youtube.com/vi/fZsAcOl_SGI/hqdefault.jpg)](https://youtu.be/fZsAcOl_SGI)