Once the thermostat is set up it can be operated by using only the buttons and the small OLED display. You may however, find it more convenient to use the web interface.



## Web interface 
A web interface was chosen because of the ability to control and monitor the thermostat from different devices. Using a diesel heater in a greenhouse or a garage you might want to control it from your computer, but have the convenience of quickly do adjustments from your phone. Or you could obviously use an old smartphone as a permanent display for the unit.

The web pages are Web App compatible and can be installed as a Web App on the home screen of your device. Read more on installing the Web App below.

Using a web interface we also have the opportunity to translate and localize. Translations are done with JSON-files that is fetched according to browser language. Files for German, French, Swedish and Norwegian is provided, and a template with the original English texts can be used for localization.

The primary page —or “Home page” shows a gauge ranging the temperature swing set by the user. By clicking the icon at the bottom left you are presented with a dialog to set the temperature, from 10 to 40 degrees Celsius or the equivalent in Fahrenheit. The swing value indicates how many degrees below the set temperature it will swing before the heater kicks in. 
The meter is interactive and the range will update automatically when you adjust the temperature settings. 


<img width="380" alt="Temperature gauge" src="https://github.com/user-attachments/assets/eea77b3c-334e-4f00-ad48-11686753c505" />
<br>
<img width="380" alt="Temperature adjustment" src="https://github.com/user-attachments/assets/86a86c01-47a9-400d-9ff2-d2cdc57d5648" />


_Note that any adjustments you do to temperature, swing or heater speed while thermostat is active are temporary. To save settings as default you must deactivate the thermostat._

If “Synchronize heater steps” is selected in settings, a bar of rectangles will also show the setting of the heater speed below the temperature gauge.

The web-interface uses Web Socket for real time communication between the controller and connected devices. Any changes made on one connected device will immediately be updated on all devices. 

The Web Socket connection may be lost if you close your phone, or temporarily loose WiFi connection. If the web interface detects the Web Socket connection is lost it will display a refresh icon in the top left corner of the page. Click the icon to re-establish the connection.


<img width="380" alt="Refresh page" src="https://github.com/user-attachments/assets/a007b915-2082-4062-9365-21fe699b85e6" />


There are three icons at the bottom of the homepage. The icon in the middle presents you with a dialogue to activate and deactivate the thermostat. Once the thermostat is activated it will control the diesel hester start and stop to maintain temperature until it is deactivated.


<img width="380" alt="Starting" src="https://github.com/user-attachments/assets/629aec94-eb05-4f73-8ae3-16536ff9d7bb" />


There are some built in safeguards that will not let you shut down the thermostat while the heater is in its startup-sequence or re-activate the thermostat while in shutdown-sequence. 


## Install as a web app
Open the thermostat website in a browser that supports web apps. Use the browser’s install option and follow the on-screen prompts. The exact wording and location can vary by device and browser.

_Chrome on a PC:_
Open the website, then select the install icon in the address bar if it appears. 
Or choose More → Cast, save, and share → Install page as app.

_Microsoft Edge on a PC:_
Open the website, then choose Settings and more → More tools → Apps → Install this site as an app.

_On an Android phone or tablet:_
Open the website in Chrome. Tap More (the three-dot menu).
Tap Install or Add to Home screen, then follow the prompts.

_On iPhone or iPad:_
In Safari, open the website, tap Share, then choose Add to Home Screen.


<img width="380" alt="Web App" src="https://github.com/user-attachments/assets/039f207b-7211-478c-b849-a4dcd36bf480" />


You should find the app as an icon on the home page of your phone or tablet. On a PC you can usually open the app from your desktop, taskbar, Start menu, or the browser’s apps page.


## Operating with buttons
There are limited functions available on the controller buttons. But when it is set up with your phone or computer you can operate the thermostat without any connected device.

The OLED display shows a lot of information in a relatively small space. After first startup the top of the screen will probably show a small wireless-icon and AP for access point mode. (WiFI if connected to a local network).
On the top right current time is shown and RTC to indicate its running on internal Real Time Clock, and NTP when the clock is synced with a network time server.


<img width="380" alt="OLED Screen" src="https://github.com/user-attachments/assets/911969d0-373a-4d8b-93cc-bdafba9f2e10" />


Next it will show a symbol of a snowflake indicating it is not heating. On the right there will be a thermometer icon, with an X over it when the thermostat is not active.

At the bottom left 8 rectangles shows the steps of the heater and by default it is set to level 5. Number of steps must be set correctly for your heater in the web interface for it to work correctly. On the right there are some tiny icons indicating settings. A tiny arrow going in a 3/4 circle indicates automatic step-control, and a small clock will indicate it is synced with NTP.
A tiny padlock indicates buttons are locked, and you’ll not be able to adjust temperature or activate the thermostat.

_Note: You can override the locked keys by pushing the middle button twice, to show the info screen (a drawing of the buttons and an arrow with “3 sec.” on it), and push the DOWN button._

You set the temperature with the up and down arrows, and the swing with left and right. 

Changes you make with the buttons on the controller are temporary, and will disappear after restart. To set default adjustments, use the web interface and set the adjustments with the thermostat deactivated.

To activate the thermostat, push and hold the middle button for 3 seconds, and the X should disappear from the thermometer symbol. 
Push and hold the middle button for 3 seconds again to deactivate.

A click on the middle button will show current network information, another click will show the “information page”.