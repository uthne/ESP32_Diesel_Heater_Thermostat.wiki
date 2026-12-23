With the controller up and running you must connect your phone to the network shown on the  OLED screen using the password provided and go to the IP-number (address).

When you connect to the thermostat via the web interface you are presented with the main page for monitoring and operating the unit. We will get back to this page under «Operating the thermostat.»

In this section we will go through setting up the thermostat for your needs on the settings page. You will find the settings page by clicking the icon at the bottom right of the screen.


## Network settings
The first section of the settings page is dedicated to setting up access to your local network. The controls are fairly easy and intuitive, but we’ll go through all of them. The two text fields are for entering the name of your network and the password. 
For convenience you can use the «Scan» button to let the controller find local networks and present hem in a clickable list below the buttons. Clicking a network name automatically moves the name to the network SSID field. Enter the password for your network an hit save. You must restart the controller and you are ready to go.

You can turn off and on your controller or click the «restart button. The page should automatically reload 20 seconds after you hit Restart, but if the controls are not responding you should manually reloads the page in your web browser.

You can erase your credentials from the controller by clicking «Delete».

<img width="380" alt="Network settings" src="https://github.com/user-attachments/assets/4451793d-1a97-42c1-97dd-fef7fe28d99a" />



## Remote Control
For the thermostat to work with your diesel heater it must have a clone of the Rf-codes from your heaters remote control / key fob. You’ll get the option to test the codes before committing and saving them. 
If you want to test the codes you should have your diesel heater close and ready for use. Have the heater completely shut off while cloning the codes – or it will start up during the process.

Push the «Clone Remote» button and you’ll see a dialogue telling you to press the START / ON button on the remote. Once the code is received it will confirm and ask you to press the STOP / OFF button.



<img width="380" alt="cloning codes" src="https://github.com/user-attachments/assets/6e9841c9-3cc6-44b9-b01b-a914643e2ba6" />



Follow the instructions for UP and DOWN buttons and you’ll be presented with a dialogue to test and/or save the codes. 
Turn on your diesel heater in idle mode if you want to test the codes. Try the UP and DOWN buttons in the dialogue and confirm your heater is responding. If your heater is ready to run, press the ON button. Let your heater go through its start sequence of about 5 to 7 minutes and try the OFF button.
At any point during the process you can select «Cancel» and any codes cloned will be dropped. Only when you hit «Save» are the codes stored in the controller. To switch to another heater/remote you simply clone another remote.


<img width="380" alt="Saving codes" src="https://github.com/user-attachments/assets/c6474a97-30bb-46b6-94e7-7e4f7717f4fb" />


The «Remote Control» button opens a dialogue with a remote control you can use at any time to manually control your heater. When the thermostat is active any changes you do to the heater speed will be temporary.
Only when the thermostat is inactive will the changes be stored ad default setting.
When the thermostat is active, the ON and OFF buttons are disabled.



Calibrate temperature 
This does what it says on the tin. This is a single point calibration but if you are using the ATH30 temperature and humidity sensor this should be sufficient. Let your controller sit for at least an half hour in stable temperature, with the sensor suspended in the air (not resting on a table or floor). Measure the temperature with a thermometer you trust, and enter the measured temperature. 

Use the «Reset calibration» toggle to zero out calibration. Any adjustments to the temperature will not be saved.

After calibration it will take about 5 seconds for the temperature to align with the new setting. The temperature is sampled approximately two times every second and the an average of the last 10 measurements are displayed.

Calibration for Fahrenheit and Celsius are stored separately, and you can calibrate each scale individually and switch between them. 
Resetting calibration with the toggle switch «Reset calibration» only applies to the scale in use.


<img width="380" alt="Calibrating temperature" src="https://github.com/user-attachments/assets/a9b21ce3-7784-47a8-a29d-f5560cd98980" />



## Heater Steps
The next selector sets the number of steps in the speed setting of your diesel heater. Most heaters have 5 or 8, but i have seen heaters with 6 and 10 steps. The number of steps are important for full automatic control of the heater.


<img width="380" alt="General settings" src="https://github.com/user-attachments/assets/c61f921a-f81a-44fb-9853-edf20a8e914c" />



## General Settings
Selecting “Use Fahrenheit” makes the thermostat work with Fahrenheit internally, and not just recalculating Celsius for the front end.

When “Synchronize heater steps” are selected, the thermostat will turn the heater down to setting “one” and then back to “default” before every start. Since the communication with the heater is one-way, the thermostat counts every step up and down. It is important that number of heater steps are set correctly above.
Only with this option selected will the bar showing heater speed be shown on the “Home page”.

Boost Mode will run the heater at full speed if the temperature is more than 9 Fahrenheit or 5 Celsius below allowed swing temperature. 

The thermostat will repeat the start or stop signal every 3 minutes if the “Repeat control signal…” option is set. Some heaters loose their mind when receiving periodic signal. So, try out this feature with your heater.

“Lock adjustments on thermostat” will lock down the ability to adjust temperature and swing, and start/stop with the physical buttons on the controller. You can override the lock by pressing the center button twice, showing the «info page» on the OLED screen, and pressing DOWN button. 
Override will last until screensaver kicks in.

You can choose not having the thermostat connecting to a WiFi network. It will always start an access point if it cannot find a network to connect to. But if you only use AP mode, startup will be  much faster if this option is selected.
For one time use, you will achieve the same by holding the DOWN button during startup.

The last switch lets you synchronize the internal clock with internet time servers. This will set up correct time and date, and adjust for Daylight Saving Time. But this is depending on setting up your time zone with the button below. 
It may look like a daunting task when you open the time zone page, but it is really not very difficult, but we will get back to that in a moment. If you deselect this option, the button below will change to “Set time manually”. 



## Language 
The webpages are set up as poly-lingual. It will automatically detect the language of the web browser and load the corresponding language… if the language file exists.
Languages are loaded as JSON-files and all texts on the pages are swapped on the fly. Currently there are English, French, German, Norwegian and Swedish language files. If your language isn’t found it will default to English. 
The default language file (language-xx-XX.json) can be copied and translated to a new language. Any language should be automatically recognized based on browser language if they are named correctly. 
If you don’t know the language code for your browser, load a HTML document with this line in your browser, and check the console:

`<script>let lang=navigator.language; console.log(lang);</script>`


If you want to add your language file to the selector on the settings page, just add an option in the selector using the pattern:

`<option value="el-GR">Greek (Greece)</option>`



## Emergency stop 
will stop the heater and deactivate the thermostat immediately (well, after you confirm the choice.) This should only be used in an emergency. Stopping the heater while in startup sequence may cause build up of soot in the burner.



## Time Zone
Correct time is not crucial for this version of the thermostat. But there are plans for scheduling in future versions, so I’m choosing to build time keeping into the program from the start.

Clicking the “Set time zone” button brings up a page with a lot of settings, and it may all seem a bit daunting at first sight. But there are a few shortcuts that makes this easier. If you’re going to set up this manually there are some bits of information you need to know. 
First of all you need to know your locations offset from GMT or UTC time. If you are east of London this is a positive number (i.e. +2 or +8 hours or something). If your country uses Daylight Saving Time for parts of the year, you’ll need to know when this period starts and ends. It usually starts at something like “Last Sunday in March at 2 am” and could end at something like “Second Sunday in November at 3 am”. 


<img width="380" alt="Time zone" src="https://github.com/user-attachments/assets/9c0612b9-a239-4bf3-b94b-597754139a29" />


Select the location closest to you from the list of presets. There are many more locations ready in the selector, but commented out. You may want to activate some of these before uploading the program to the ESP32.
If you can’t find a suitable location, just use “UTC (no DST)” and select your offset in hours (and minutes). Input information about your Daylight Saving Time if necessary and click Save.

The page will create a POSIX Time Zone string which is used to obtain the correct time form ‘pool.ntp.org’ or ‘time.google.com’. The Real Time Clock connected to the ESP32 has its own battery and will keep the time for years, but it will be synchronized with NTP once a day when connected to the internet.

Since it already use a POSIX string, it is only reasonable you should be able to upload a ready string for your location. Strings for your specific location can be obtained by prompting an AI chat bot like ChatGPT or Google. Prompt for something like “POSIX Time Zone string for Stockholm”.
Sadly AI is notoriously inaccurate and tend to make up facts it doesn’t know. And we don’t want garbled strings, so I’ve taken the effort to make a reverse parser that parses, verifies, and lay your string out in the form. 


<img width="380" alt="POSIX String" src="https://github.com/user-attachments/assets/e235cb3f-9a9f-4101-b35c-1731b633a80e" />


_To be honest, this Time Zone script has developed from just looking for – and not finding any complete scripts – into a project of its own, simply by the sheer scope of the task. And it has been published on its own with some examples, ready to implement into other projects._



## Setting time manually 
If you’re not planning on using the thermostat connected to the internet, you may want to set the time manually. Deselecting the option to “Synchronize clock with NTP” changes the button below to “Set time manually”, and brings up a page for setting date and time.
The date/time field initially grabs the time from your device’s clock, but you can set it manually with the pop up date/time selector. “Update field continuously” will continuously grab the time from your device, making it correct(-ish) whenever you save.


<img width="380" alt="Setting time manually" src="https://github.com/user-attachments/assets/66496a0a-bfe7-4023-9853-07708e01f416" />
