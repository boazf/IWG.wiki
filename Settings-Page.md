The web application implement a settings page. Using this page the user can control the various parameters of the application. When clicking the Settings option in the web application's menu you are switched to the following web page:

<h2>Basic Settings</h2>
<kbd>
<img alt="Basic Setting" src="https://github.com/boazf/IWG/blob/master/images/BasicSettingsScreenshot.png"/>
</kbd><br/>

Using this page the user can disable auto-recovery. This is useful when you intentionally disconnect internet, like when you make changes to your internet infrastructure and you don't want that the device will start recovery cycles while you are making the changes. While auto-recovery is disabled, the user will see a note in the control page that auto-recovery is disabled. The user can still initiate router or modem recoveries by pressing the corresponding switch, or check connectivity and start recovery cycles if there is no connectivity.

The second configurable parameter is the LAN address to which the application sends ping messages to verify connectivity. This parameter can be left blank and so the application will not test LAN connectivity.

The third parameter is some internet address that the application sends ping messages to verify internet connectivity. The fourth parameter is a secondary internet address to test connectivity. The application is using this address when the first address failed to respond to ping message. Only if both addresses fails to respond to ping messages, recovery cycles begin. It is possible to leave either one of the internet addresses blank. Then connectivity will be checked only against one address. However one address at least should be non-blank.

Next is controlling periodic restart. It is possible to set time for when once in 24 hours the router and/or the modem will be restarted regardless of whether there is internet connectivity. It is useful to set the time to when usually there is no planned Internet activity. This in most cases will prevent restarting Internet during the day. It is possible to separately select whether the router will be restarted and/or the modem will be restarted. If both devices are set to restart, they will restart together at the same time. If both devices are selected to not restart, the time control is disabled and its value is ignored.

Any change in the parameters should be followed by clicking on the save button, else non of the changes will take in effect.

<h2>Advanced Settings</h2>
When clicking on the Advanced tab, the following screen appears:

<kbd>
<img alt="Advanced Settings" src="https://github.com/boazf/IWG/blob/master/images/AdvancedSettingsScreenshot.png"/>
</kbd><br/>

This screen is used for more advanced application settings. The first two parameters sets the router and modem disconnect time. This is the time period that the modem or router is disconnected from power. The third and fourth parameters sets the maximum time to wait for internet connectivity to resume after the power was turned off and on to the corresponding device (router or modem). Connection test period sets the time between connectivity checks. This is the time period between sending ping messages for validating connectivity. When limit recovery cycles is turned off, recovery cycles will continue infinitely until internet connectivity is resumed. When limit recovery cycles is set to on, the number of recovery cycles is set to a maximum number. If this number of recovery cycles exceeds, recovery is declared as failed recovery. The application will continuously check internet connectivity and if connectivity is resumed it will switch to connected state. While recovery is in failed state, the user can still initiate router or modem recovery cycles and also trigger connectivity checks from the control page. The last parameter is Daylight Saving time (DST). This should be set to on during DST and off otherwise. If this parameter is not set correctly then shown history records will be off by an hour.

<h2>History Settings</h2>
When clicking on the History tab, the following screen appears:

<kbd>
<img alt="History Setup" src="https://github.com/boazf/IWG/blob/master/images/HistorySettingsScreenshot.png"/>
</kbd><br/>

This screen is used to setup the maximum number of history records to store. If the number of records is reduced, latest records are deleted. Enlarging the number back to what is was before, or larger, will not make the deleted records to reappear.

All configuration parameters are stored in EEPROM memory so it will persist over shutdowns. Also history records are stored in EEPROM memory.

It is possible to switch between settings tabs without saving changes. However after making all changes it is necessary to press the save button in order to make the changes take in effect. All changes in all tabs will be stored and take in effect. If the cancel button is presses all modifications will be lost and the control page will be shown. If selecting a menu item, all modifications will be lost and the corresponding page will be shown.

<h2>System Settings</h2>
When clicking the System tag, the following screen appears:

<kbd>
<img alt="System Setup" src="https://github.com/boazf/IWG/blob/master/images/SystemSettingsScreenshot.png"/>
</kbd><br/>

<b>Current Version</b> is the version that is currently running on the device.<br/>
<b>OTA Version</b> is the current version stored in the OTA server.<br/>
<b>Refresh</b> button re-reads the OTA version and updates it in the screen<br/>
<b>Upgrade</b> button upgrades the device version from the OTA server. During upgrade, a progress bar appears to reflect upgrade progress. After upgrade is complete, the page is waiting for the device to start. When the device is started, it automatically navigates to the control page.<br/>
<b>Reboot</b> button restarts the device. This is a cold restart. That is, power is disconnected and then reconnected to the device. This is done using the hardware watchdog. After rebooting, the page is waiting for the device to start. When the device is started it automatically navigates to the control page. During the reboot the power to the router and the modem remains on, though the power lamp indicators are turned off.<br/>
<b>Factory Reset</b> button restores the IWG device to its original factory settings. When a factory reset is performed, all user-configurable settings stored on the device are erased and replaced with their default values. 

**⚠️ Warning:** A factory reset permanently removes the current configuration. Make sure you have a record of any settings you may need to restore before performing the reset. Factory reset can also be useful if the stored configuration becomes corrupted or if incorrect settings prevent the device from operating normally. 

### Factory Reset During Power-Up

A factory reset can be initiated manually while powering up the device. This provides a way to restore the factory configuration even when the web interface is not accessible.

To perform a factory reset:

1. Press and hold the **blue button** while powering up the device. The **blue indicator** will light up.
2. Release the blue button, then press the **red button** located next to it. The **red indicator** will light up.
3. Release the red button, then press the **yellow button**. The **yellow indicator** will light up.
4. Release the yellow button.

The entire sequence must be completed **within 10 seconds from power-up**. If the sequence is not completed within this time, the factory reset is cancelled and the device will continue its normal startup using the **current configuration**.

If the sequence is completed successfully within 10 seconds, the device will perform a **factory reset**, replacing the current configuration with the factory-default settings. The device will then start using the default configuration.

> **⚠️ Warning:** A factory reset erases all user-configurable settings and recovery history data. This procedure should be used only when you intentionally want to restore the device to its factory-default configuration.