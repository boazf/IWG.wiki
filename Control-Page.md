The main page of the web application is the control page:

![Control Page](https://github.com/boazf/IWG/blob/master/images/ControlPageScreenShot.png)

Using this page you can manually initiate router or modem recovery cycles. You see the time since last recovery in the form: days.hours:minuts:seconds. The application is checking the connectivity once in every few minutes (configurable). So if you think that there is some problem with connectivity you can press the "Check Connectivity" button and the application will immediately check the connectivity and will start recovery cycles if necessary. When recovery is on going the screen shows the current state and is automatically updated when recovery phases are changing and when connectivity is resumed. Following is a screenshot when the router power is disconnected.

![Router Recovery](https://github.com/boazf/IWG/blob/master/images/RouterRecoveryScreenshot.png)

After a few seconds when router power is turned on, the switch state is set to on too. When recovery is on going, all screen controls are disabled.

The way that the screen is updated is using HTTP event-stream communications. This way the server (Arduino) is updating the client (the browser). This holds a TCP socket opened while the client is present. This limits the number of clients that can simultaneously be connected since the number of sockets is limited. The server will close sockets of clients that are no longer connected, but it may take some time until it happens. For each event notification that the server is sending to the client, the client responds with an acknowledgment that it is still up. If such an acknowledgment is not received within 5 seconds, the server assumes that the client is not up anymore and it closes the socket. Also once in every 5 minutes the server closes sockets. If the client is still up, it will receive a notification that the server closed the connection and it will request to reconnect and so the connection will resume.
