The main page of the web application is the control page:

<kbd>
<img alt="Control Page" src="https://github.com/boazf/IWG/blob/master/images/ControlPageScreenShot.png" />
</kbd><br/>
Using this page you can manually initiate router or modem recovery cycles. You see the time since last recovery in the form: days.hours:minuts:seconds. The application is checking the connectivity once in every few minutes (configurable). So if you think that there is some problem with connectivity you can press the "Check Connectivity" button and the application will immediately check the connectivity and will start recovery cycles if necessary. When recovery is on going the screen shows the current state and is automatically updated when recovery phases are changing and when connectivity is resumed. Following is a screenshot when the router power is disconnected.

<kbd>
<img alt="Router Recovery" src="https://github.com/boazf/IWG/blob/master/images/RouterRecoveryScreenshot.png" />
</kbd><br/>

After a few seconds when router power is turned on, the switch state is set to on too. When recovery is on going, all screen controls are disabled.

The way that the screen is updated is using HTTP event-stream communications. This way the server (Arduino) is updating the client (the browser) whenever there is a change in the state. This holds a TCP socket opened during the entire time that the client is present. This limits the number of clients that can simultaneously be connected since the number of sockets is limited. Especially in case of Ethernet Shield is used.

The following video clip demonstrates a complete **recovery cycle**. The process starts when the **Check Connectivity** button is clicked. Connectivity is checked for several seconds, after which the system determines that no connection is available. The router recovery process then begins. Power to the router is disconnected, and the status line is updated accordingly. After a short delay, power is restored to the router. The system continues monitoring connectivity until the connection is re-established, at which point the status line is updated to indicate successful recovery. From the moment the **Check Connectivity** button is clicked until the recovery cycle is complete, the screen is dimmed and all controls are disabled. This prevents the user from performing any action that could interfere with the recovery process.

[![Recovery Cycle demonstration](https://img.youtube.com/vi/fZsAcOl_SGI/hqdefault.jpg)](https://youtu.be/fZsAcOl_SGI)