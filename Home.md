# ESP32 Diesel Heater Thermostat

## INTRO
This is a thermostat for diesel heaters with a 433MHz key fob style remote control. The thermostat controls the diesel heater using a clone of the key fob remote.  

In this description the word “thermostat” is referring to the programmed functionality, while the physical device is referred to as the “controller”.

The controller is based around an ESP32 DevKit C board, with an AHT30 temperature and humidity sensor, a 433MHz transmitter and receiver. It also has a  DS3231 Real Time Clock with backup battery, that can be synchronized from NTP.

There is also a small OLED screen to monitor the temperature, two LED lights and five physical buttons to adjust the thermostat.

The main interface for monitoring, controlling and setting up the thermostat are web pages served from a local access point or through your local WiFi network. Upon first start the thermostat will set up a WiFi access point. You must connect your phone or other device to this access point to connect the controller to your local network.

A short press on button number 5, normally the button placed in the center will display the name of the network, password and IP-address on the small OLED screen.

The thermostat is in principle a relatively simple function. You set your desired temperature and allowed temperature swing in Celsius or Fahrenheit, and activate the thermostat. The thermostat will start and stop the heater automatically when needed 

- Thermostat working with Celsius or Fahrenheit natively.
- Controls diesel heater with Rf-codes copied from the heaters remote control.
- Easy to use web interface for settings and control. 
- Real time and synchronous updates in web interface across multiple devices.
- Multi-lingual with support for additional local languages.
- Can be operated with OLED screen and buttons without web-interface.
- Low power consumption it can run for days off a couple of 18660 rechargeable batteries.
- Speed of heater can be manually or automatically controlled. 
- Boost Mode for extra heating when temperature is low.
- Creates its own Access Point or connects to your local WiFi network.
- Internal Real Time Clock with backup battery
- Internal clock can be synchronized with NTP clock over internet.
- Ready for scheduling in future updates.


<img width="2000" height="1268" alt="controller" src="https://github.com/user-attachments/assets/6b1d9f1b-d59e-44ab-882f-c8a6a8a5c32e" />
