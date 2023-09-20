[See this link for a Photon 2 Tutorial created by Sudhu.](https://github.com/loopstick/Photon2_Tutorial)

## _This documentation assumes a few things:_

1. you have installed the basic MDes TDF dev environment.  If you have not done this yet, please follow the instructions found [here](https://github.com/Berkeley-MDes/desinv-202/wiki/TDF-Software:-Installing)
1. you are able to log onto the `eduroam` network via your calnet ID credentials

### Initial physical setup 

1. connect your Photon 2 device to your computer via usb (you may need a dongle if you have a usb-c port)
1. the status LED should be flashing blue (Wi-Fi listening mode)
1. if it is not, put the device in listening mode by holding the `MODE` button for between 3-10 seconds 
<br><br><img width="200" alt="photon2-rendering" src="https://github.com/Berkeley-MDes/desinv-202/assets/2237372/22a9020d-dbc8-430e-98e1-222c7d7f6b7f">

### VS code

1. open up vs code
1. in the left sidebar, click the "Particle Workbench" icon 
<br><br><img width="300" alt="particle workbench icon" src="https://github.com/Berkeley-MDes/desinv-202/assets/2237372/8b6ca1b1-d9ab-4303-b976-e918bc77ebb1">

1. Use cmd+shift+P to open the Command Palette, then type "Serial Monitor" - click on "Particle: Serial Monitor" to open the Serial Monitor. 
1. select the serial port of your device (which will have "particle" in the name) 
<br><br><img width="500" alt="serial port select" src="https://github.com/Berkeley-MDes/desinv-202/assets/2237372/499ab3e2-5fea-48be-a5d8-f8e6e0c7bad3">

1. toggle terminal mode to 'on' 
<br><br><img width="250" alt="terminal mode" src="https://github.com/Berkeley-MDes/desinv-202/assets/2237372/afbebf23-aae1-4dd0-8b61-6ac0d62cefcb">

1. click "start monitoring"
1. your keyboard input will now be captured and sent to the device via usb serial
1. type 'm' to request the mac address
1. copy the MAC address that is returned via the serial stream 

### Campus Wi-Fi setup

1. log on to eduroam with your calnet ID
1. navigate to [this page](https://portal.berkeley.edu/people/wifi_access) 
1. under "Berkeley-IoT Wi-Fi Network Devices" click on `Manage devices`
1. click `Create New`
1. enter in the MAC address you copied in the earlier steps
1. issue the device a name
1. copy your password somewhere safe so that you will remember it

### Get your device on the IoT network

1. go back to VS code
1. open the particle workbench
1. disable serial monitor
1. click on terminal tab
1. type `particle serial wifi`
1. when prompted to look for networks, "say yes" by typing 'y' and `enter`
1. use your up/down arrow keys to select, navigating to the `Berkeley-IoT` network, and hit `enter` (note: there may be duplicates; you can just choose one)
1. when prompted to detect the security type, "say yes" by typing 'y' and hit `enter`
1. when prompted to enter your device's IoT password, type it in and hit `enter` (this is the password generated in the above section labeled "Campus Wi-Fi setup")

You're all set!
Your device is now configured and registered with the Berkeley IoT network and is ready to operate.  :)
