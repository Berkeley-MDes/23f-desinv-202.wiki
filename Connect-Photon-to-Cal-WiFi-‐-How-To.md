## method 1  <br> <br>
In order to use Cal WiFi with our Photons we must register our device with the 
[Berkeley IoT Wi-Fi network](https://portal.berkeley.edu/wifi_access/devices) <br><br>
In order to register the device we must first obtain the MAC address of our device

install Particle Command Line Interface (install instructions [here](https://docs.particle.io/getting-started/developer-tools/cli/)) <br>
in Terminal, type: ```$ particle serial mac``` <br> <br>
This will return your device's MAC address which you can use to register your device with the [Berkeley IoT Wi-Fi network](https://portal.berkeley.edu/wifi_access/devices). <br>
Make sure you record the password that is generated, as you will not be able to see it again.

reference: [getting started at Duke](https://colab.pages.oit.duke.edu/-/external-docs/-/jobs/31499/artifacts/_book/guides/photon.html) <br><br>
******************************************************************************************************************* <br><br><br>

## method 2  <br><br>
In order to use Cal WiFi with our Photons we must register our device with the 
[Berkeley IoT Wi-Fi network](https://portal.berkeley.edu/wifi_access/devices) <br><br>

In order to register the device we must first obtain the MAC address of our device <br><br>

The code (st-macaddress.ino) asks the device to print (to serial) its own MAC address. 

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

We will read the serial output in Terminal and use the info to register the device <br>
install Particle Command Line Interface (install instructions [here](https://docs.particle.io/getting-started/developer-tools/cli/)) <br>
in Terminal: ```$ particle serial monitor``` connects to the Photon serial output

![ST_MacAddress_code_output](https://github.com/Berkeley-MDes/desinv-202/assets/33500510/ee92ed09-a6bd-49da-ba07-9827198e21ca)

Once you have the MAC address you can use it to register your device with the [Berkeley IoT Wi-Fi network](https://portal.berkeley.edu/wifi_access/devices) <br>
Make sure you record the password that is generated, as you will not be able to see it again. <br><br>
******************************************************************************************************************* <br><br><br><br><br>




## Connecting to Wifi 

must set credentials: <br>

[https://docs.particle.io/reference/device-os/firmware/#setcredentials-](https://docs.particle.io/reference/device-os/firmware/#setcredentials-)