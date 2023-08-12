## Connecting to Wifi 

### Connect to Wifi - method 1 (worked 1 of 1 times) 

- (must check if Berkey-IoT credentials work on campus) 

set credentials in code: 

Must be flashed when ALREADY connected to a WiFi network (<-gotcha!)

```
// from : http://patrick.ble.si/particle-manual-wifi-creds

SYSTEM_MODE(SEMI_AUTOMATIC);

void setup() {
    Serial.begin();
  WiFi.on();    
  WiFi.disconnect();    
  //WiFi.clearCredentials();  // suggest not using this line in case something fails, best to keep old WiFi locations in memory
  WiFi.setCredentials("network", "password");   // network #1 
  // WiFi.setCredentials("network", "password");   // network #2
  // WiFi.setCredentials("network", "password");   // network #3 
  // WiFi.setCredentials("network", "password");   // network #4 
  // WiFi.setCredentials("network", "password");   // network #5 <- maximum stored

  WiFi.connect(); ;     //connect to WiFi
  waitUntil(WiFi.ready); 
  Particle.connect();  //connect to cloud
  
  Serial.println("did it!!!");

  // Rest of setup code goes here
}

void loop() {
  // Do more stuff here
}
```

---


### Connect to Wifi - method 2 (worked 3 of 3 times <- but is not a robust solution)

Re-set up photon as if the first time: https://setup.particle.io/?family=photon&device=photon 

This is NOT a good option as it erases all stored Wifi locations from memory 

* update OS
* add product
* name device
* enter WiFi network and password

---

# Find MAC Address

## Find MAC Address - method 1  (works reliably in Listening mode) 
In order to use Cal WiFi with our Photons we must register our device with the 
[Berkeley IoT Wi-Fi network](https://portal.berkeley.edu/wifi_access/devices) <br>
In order to register the device we must first obtain the MAC address of our device

install Particle Command Line Interface (install instructions [here](https://docs.particle.io/getting-started/developer-tools/cli/)) <br>
in Terminal, type: ```$ particle serial mac```
if you get: ```Could not get MAC address: Serial timed out``

the status LED should be flashing blue (Wi-Fi listening mode)
if it is not, put the device in listening mode by holding the MODE button for between 3-10 seconds
in Terminal, type: ```$ particle serial mac```

This will return your device's MAC address which you can use to register your device with the [Berkeley IoT Wi-Fi network](https://portal.berkeley.edu/wifi_access/devices). 
Make sure you record the password that is generated, as you will not be able to see it again.

reference: [getting started at Duke](https://colab.pages.oit.duke.edu/-/external-docs/-/jobs/31499/artifacts/_book/guides/photon.html) 

---

## Find MAC Address - method 2  (worked 2 of 2 times)

* In order to use Cal WiFi with our Photons we must register our device with the [Berkeley IoT Wi-Fi network](https://portal.berkeley.edu/wifi_access/devices)
* In order to register the device we must first obtain the MAC address of our device 
* The code (st-macaddress.ino) asks the device to print (to serial) its own MAC address:

```
void setup() {
  Serial.begin();
}

void loop() {
  byte mac[6];
  WiFi.macAddress(mac);
  for (int i=0; i<6; i++) 
    Serial.printf("%02x%s", mac[i], i != 5 ? ":" : "\r\n");
  delay(1000);
}
```

We will read the serial output in Terminal and use the info to register the device 

* install Particle Command Line Interface (install instructions [here](https://docs.particle.io/getting-started/developer-tools/cli/)) 
* in Terminal: `$ particle serial monitor` connects to the Photon serial output

![ST_MacAddress_code_output](https://github.com/Berkeley-MDes/desinv-202/assets/33500510/ee92ed09-a6bd-49da-ba07-9827198e21ca)

Once you have the MAC address you can use it to register your device with the [Berkeley IoT Wi-Fi network](https://portal.berkeley.edu/wifi_access/devices) 
Make sure you record the password that is generated, as you will not be able to see it again.

---

## Find MAC Address - method 3: via VS Code terminal () 

* log into eduroam on computer
* connect particle via usb to computer
* Open up VS Code
* click on terminal (`Launch CLI` button) from the particle workbench
* type `particle serial mac`

---

## Find MAC Address - method 4: via PUTTY

* The device needs to be in 'listening mode', which is flashing blue. 

* To put your device in [Listening Mode](https://docs.particle.io/troubleshooting/led/photon/#listening-mode), hold the SETUP button for three seconds, until the RGB LED begins blinking blue.

* Use Putty (or whatever) to connect to the device via serial port and type 'm'. 


---

# reference links and workspace below:
---

set credentials in code: 

[https://docs.particle.io/reference/device-os/firmware/#setcredentials-](https://docs.particle.io/reference/device-os/firmware/#setcredentials-)

```
// Connects to a network secured with WPA2 credentials.
WiFi.setCredentials(ssid, password);
WiFi.setCredentials("My_Router", "mypasswordishuge");

//Annea:
WiFi.setCredentials("Berkeley-IoT", "1*mQr8nK");  // MAC address 6c:0b:84:e5:c4:40

//Pauline:
WiFi.setCredentials("Berkeley-IoT", "%T,95hN5");  // MAC address 6c:0b:84:e5:c8:b1
```


[Working with Berkeley-IoT WiFi reference](https://berkeley.service-now.com/kb_view.do?sysparm_article=KB0014403)

Connecting to Berkeley-IoT
NOTE: If your device supports automatically changing the MAC address of the wireless interface (sometimes referred to as private MAC or MAC randomization) this feature must be disabled to use Berkeley-IoT.

After you've created a password (also known as a pre-shared key) for your device following the instructions below you are ready to connect to the Berkeley-IoT network.

There are hundreds of devices, if not thousands, that will work with Berkeley-IoT so it's not possible to describe how to connect each kind. The general process to connect is:

Choose Wireless from the menu

Either select Berkeley-IoT from the available list of networks, or have it search for available networks and then select it. If you don't see Berkeley-IoT in the list then you are not within range of the network and you can't join

Once the network has been selected you will usually be prompted to enter a password or pre-shared key. That's where you enter the key you created on Berkeley Portal
You should then connect. If you don't make sure you have the MAC for the device and haven't typoed the password.

Your device should have instructions on how to connect it to wireless networks, if you have any difficulty you should refer back to that documentation. Our help desks can help you with account problems but we can't help you figure out how to make the connection. 

## Other Reference Links
https://community.particle.io/t/photon-how-to-provide-new-wifi-credentials/19037/15

http://patrick.ble.si/particle-manual-wifi-creds

https://docs.particle.io/reference/device-os/api/wifi/setcredentials/

https://docs.particle.io/troubleshooting/led/photon/#looking-for-internet


## 
Web Console for Photon2:
https://docs.particle.io/tools/developer-tools/configure-wi-fi/

Web Console for Photon:
https://docs.particle.io/tools/doctor/

## maybe - to use Enterprise (network, username, password)<br>
https://docs.particle.io/getting-started/setup/wpa2-enterprise/
