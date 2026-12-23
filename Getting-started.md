## GETTING STARTED

Upon first start the thermostat controller will set up a WiFi access point. You have to log on to the network it sets up with your phone or computer. The network name and IP address for the setup page are displayed on the OLED screen at startup. You can access this information again by clicking the middle button (No 5).

If you have entered the credentials for your local WiFi, the thermostat will try to connect to your network. Information about the network and IP address are displayed at startup, and are accessible by clicking the middle button.

You can override the settings at startup. By holding the DOWN button you will override the wifi settings and set up an Access Point. Holding the UP button will override the «Do not connect to WiFi» setting in preferences. Hold the buttons while turning the controller on, and keep holding until the green light turnes on.

The red light will show some «error codes» at normal startup if something fails:

- Blinking with equal on/of length of half a second (500/500 ms) indicates screen initialisation failure.
- Blinking long on / short off (800/200 ms) is a temperature sensor initialisation failure.
- Blinking short on / long off (200/800 ms) if the LittleFS filesystem cannot be read.
- Blinking one second on / one second off is a WiFi failure.

There is no error code for failing to initialise the 433 MHz radio sender and receiver. The transmitter has a one way data line, and the ESP32 do not know if it is working. The receiver is only initialised when you ask it to clone Rf-codes and are disabled again once the codes are read.

After startup the WiFi information will be shown for a few seconds before the main screen appears.

If the buttons are not responding, the key-lock may have been set in the preferences. A tiny padlock symbol in the bottom right corner of the screen indicate key-lock is on. In a bind you can override the key-lock by pushing the middle button twice, showing the info screen, and then pushing the DOWN button.
The override will last until the controller is turned off. 