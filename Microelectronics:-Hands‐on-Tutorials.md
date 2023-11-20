### Introductory [Particle.io](https://www.particle.io/) Tutorials

- [Intro Photon 2 Tutorial](https://github.com/loopstick/Photon2_Tutorial) using the Particle Web IDE, written by Sudhu

- [Introductory Particle Workbench Tutorial](https://github.com/Berkeley-MDes/tdf-fa23-equilet/blob/main/_pw_tutorial/_readme.md) using the Photon 2 & VS Code, written by Jeffrey

---

### Supplementary [Particle.io](https://www.particle.io/) Tutorials: Step-by-step w/ specific hardware configurations

#### [Button -> LED pulse rate](https://github.com/Berkeley-MDes/tdf-fa23-equilet/tree/main/project_demonstrables/particle_workbench/button_led_pulse#readme)
  - **Description:** Press a button to change the blinking period of an LED.  
  - **Download** associated files [here](https://github.com/Berkeley-MDes/desinv-202/releases/download/1.4.1/button_led_pulse.zip)

#### [Accel -> Servo](https://github.com/Berkeley-MDes/tdf-fa23-equilet/blob/main/project_demonstrables/particle_workbench/accel_to_servo/README.md)
  - **Description:** Orient an accelerometer to change the position of a servo motor
  - **Download** associated files [here](https://github.com/Berkeley-MDes/desinv-202/releases/download/1.4.2/accel_to_servo.zip)

#### [FSR -> LED color](https://github.com/Berkeley-MDes/tdf-fa23-equilet/blob/main/project_demonstrables/particle_workbench/fsr_to_ledcolor/README.md)
  - **Description:** apply continuous pressure onto an FSR, yielding different color fading in an RGB LED
  - **Download** associated files [here](https://github.com/Berkeley-MDes/desinv-202/releases/download/1.4.3/fsr_to_ledcolor.zip)

#### [Button Send on change](https://github.com/Berkeley-MDes/tdf-fa23-equilet/blob/main/project_demonstrables/particle_workbench/basic_button_soc/README.md)
  - **Description:** Send a value to the Particle cloud only when a value changes within a `loop()`
  - **Download** associated files [here](https://github.com/Berkeley-MDes/desinv-202/releases/download/1.4.4/basic_button_soc.zip)

#### [Potentiometer -> OLED](https://github.com/Berkeley-MDes/tdf-fa23-equilet/blob/main/project_demonstrables/particle_workbench/potentiometer_to_oled/README.md)
  - **Description:** Display the value of a potentiometer on an OLED screen via the I2C bus
  - **Download** associated files [here](https://github.com/Berkeley-MDes/desinv-202/releases/download/1.4.5/potentiometer_to_oled.zip)

#### [Publish/Subsribe introduction](https://github.com/Berkeley-MDes/tdf-fa23-equilet/blob/main/project_demonstrables/particle_workbench/publish_subscribe/README.md)
  - **Description:** Get your clouds dirty with Particle.io's publish/subscribe model
  - **Download** associated files [here](https://github.com/Berkeley-MDes/desinv-202/releases/download/1.4.6/publish_subscribe.zip)
---

## General software links

**general coding practice**

- debouncing code (software-based) in your projects [link](https://hackaday.com/2010/11/09/debounce-code-one-post-to-rule-them-all/)
- interrupts() [link](https://www.jeremyblum.com/2011/03/07/arduino-tutorial-10-interrupts-and-hardware-debouncing/)
- sending sound over the internet [link](https://particle.hackster.io/middleca/sending-sound-over-the-internet-f097b4)

**max/msp**

- max audio/media processing environment [link](https://cycling74.com/products/max)
- odot library [link](https://github.com/CNMAT/CNMAT-odot)

**python openSoundControl**

- python osc (command line access to serial port) [link](https://pypi.org/project/python-osc/)

**tone.js**

- tone.js working demos in the browser [link](https://tone-demos.glitch.me/)
- main page [link](https://tonejs.github.io/)
- demos [link](https://tonejs.github.io/demos)
- examples [link](https://tonejs.github.io/examples/)
- basic synth [link](https://github.com/Tonejs/Tone.js/wiki/BasicSynth)
- tone.js wiki [link](https://github.com/Tonejs/Tone.js/wiki)
- docs [link](https://tonejs.github.io/docs/14.7.77/index.html)

**openProce55ing / p5js**

- trending sketch files [link](https://openprocessing.org/discover/#/trending)
- rikkas7 openProce55ing demo [link](https://openprocessing.org/sketch/1976325)
- rikkas7 associated tutorial [link](https://github.com/rickkas7/particle-processing-rk)
- p5 particle sketch in the cloud [link](https://github.com/alblaine/particle-photon-P5-example/tree/master)
- integrate p5js into your web page [link](https://www.codecademy.com/learn/learn-p5js/modules/p5js-introduction-to-creative-coding/cheatsheet)

**multiple serial objects**

- arduino forum post [link](https://forum.arduino.cc/t/two-serial-objects-possible/330003/6)
- software serial [link](https://docs.arduino.cc/learn/built-in-libraries/software-serial)

**github copilot**

- use cases [link](https://github.blog/2022-09-14-8-things-you-didnt-know-you-could-do-with-github-copilot/)

**adafruit fritzing lib**

- use these in your fritzing projects [link](https://github.com/adafruit/Fritzing-Library/)

---

## General hardware links

**General hardware practice**

- look up resistor values [link](https://www.digikey.com/en/resources/conversion-calculators/conversion-calculator-resistor-color-code)
- frizting (model/share your circuits) [link](https://fritzing.org/)
- flux pcb builder [link](https://www.flux.ai/p)
- basic electronics overview: instructables [link](https://www.instructables.com/Basic-Electronics/)
- hardware debouncing (inline capacitor) [link1](http://www.labbookpages.co.uk/electronics/debounce.html) [link2](http://www.nerdkits.com/forum/thread/537/) 
- addressing multiple i2c devices [link](https://electropeak.com/learn/connect-multiple-i2c-devices-to-arduino-using-i2c-multiplexer-tca9548a/)
- forum post on color conventions [link](https://forum.arduino.cc/t/wire-colour-conventions/910171)
- flyback diodes [link](https://forum.arduino.cc/t/flyback-diodes-and-why-you-need-them/675409)

**lipo battery**

- sparkfun battery care [link](https://learn.sparkfun.com/tutorials/single-cell-lipo-battery-care/connecting-and-disconnecting-a-lipo-batterys-jst-connector)

**Temperature sensing (dht11-specific)**

- random nerd tutorial [link](https://randomnerdtutorials.com/complete-guide-for-dht11dht22-humidity-and-temperature-sensor-with-arduino/)
- particle library [link](https://docs.particle.io/reference/device-os/libraries/a/Adafruit_DHT_Particle/)

**Thermistor**

- Thermistor temp [link](https://www.circuitbasics.com/arduino-thermistor-temperature-sensor-tutorial/)

**music-maker featherwing**

- music maker shield [link](https://learn.adafruit.com/adafruit-music-maker-featherwing/)

**dotstar**

- library installation [link](https://learn.adafruit.com/adafruit-dotstar-leds/arduino-library-installation)
- particle lib [link](https://docs.particle.io/reference/device-os/libraries/d/dotstar/)
- technobly particle dotstar [link](https://github.com/technobly/Particle-DotStar)
- adafruit usage [link](https://learn.adafruit.com/adafruit-dotstar-featherwing-adafruit/usage)
- adafruit gfx lib [link](https://learn.adafruit.com/adafruit-gfx-graphics-library/)
- adafruit: new guide [link](https://blog.adafruit.com/2017/10/02/new-guide-adafruit-dotstar-featherwing-adafruitlearningsystem/)

**servo**

- arduino: servo motor basics [link](https://docs.arduino.cc/learn/electronics/servo-motors)
- diot: wire a servo [link](https://diotlabs.daraghbyrne.me/docs/controlling-outputs-motors/servo/#step-1-wiring-a-servo)
- [link](https://adafruit.github.io/Adafruit-PWM-Servo-Driver-Library/html/class_adafruit___p_w_m_servo_driver.html)
- general information [link](https://phas.ubc.ca/~kotlicki/Physics_319/servos.html)

**servo-wing**

- adafruit overview [link](https://learn.adafruit.com/adafruit-8-channel-pwm-or-servo-featherwing/overview)
- adafruit library reference [link](https://learn.adafruit.com/adafruit-8-channel-pwm-or-servo-featherwing/library-reference)
- adafruit usage [link](https://learn.adafruit.com/adafruit-8-channel-pwm-or-servo-featherwing/using-the-adafruit-library)

**stepper motor**

- stepper motor + ultrasonic sensor [link](https://forum.arduino.cc/t/run-stepper-motor-and-ultrasonic-sensor-at-the-same-time/975473/24)
- adafruit stepper dc motor overview [link](https://learn.adafruit.com/adafruit-stepper-dc-motor-featherwing)

**dc motor **

- using a transistor for higher current/voltage [link](https://docs.arduino.cc/learn/electronics/transistor-motor-control)]
- servo motor vs. dc motor [link](https://robocraze.com/blogs/post/what-is-the-difference-between-servo-motor-vs-dc-motor)
- dealing with motor noise [link](https://www.pololu.com/docs/0J15/9)

**rtc / datalogger lib**

- adafruit: using the real time clock [link](https://learn.adafruit.com/adafruit-adalogger-featherwing/using-the-real-time-clock)
- adafruit: rtc with arduino [link](https://learn.adafruit.com/adafruit-adalogger-featherwing/adafruit2-rtc-with-arduino)
- adafruit: using the sd card [link](https://learn.adafruit.com/adafruit-adalogger-featherwing/using-the-sd-card)
- adafruit rtc library port [link](https://github.com/rickkas7/Adafruit_RTClib_RK)
- adafruit datalogger library port [link](https://docs.particle.io/reference/device-os/libraries/a/AdafruitDataLoggerRK/)

**potentiometers**

- potentiometers w/ arduino [link](https://www.instructables.com/How-to-use-Potentiometer-Arduino-Tutorial/)

**fsr**

- force sensitive resistors [link](https://diotlabs.daraghbyrne.me/docs/working-with-sensors/fsrs/#using-a-force-sensitive-resistor-fsr)

**oled**

- wiring docs [link](https://learn.adafruit.com/monochrome-oled-breakouts/wiring-128x64-oleds)
- arduino lib & examples [link](https://learn.adafruit.com/monochrome-oled-breakouts/arduino-library-and-examples)
- makeability tutorial [link](https://makeabilitylab.github.io/physcomp/advancedio/oled.html)
- instructables: getting started [link](https://www.instructables.com/Getting-Started-With-OLED-Displays/)
- oled datasheet [link](https://cdn-shop.adafruit.com/datasheets/SSD1306.pdf)

**rfid units**

- medium article [link](https://medium.com/autonomous-robotics/an-introduction-to-rfid-dc6228767691)

---

## Platforms 

**edge impulse information**

- command line interface installation [link](https://docs.edgeimpulse.com/docs/tools/edge-impulse-cli/cli-installation)
- particle photon info [link](https://docs.edgeimpulse.com/docs/development-platforms/officially-supported-mcu-targets/particle-photon-2)

**edge impulse tutorials**

- continuous motion recognition [link](https://docs.edgeimpulse.com/docs/tutorials/end-to-end-tutorials/continuous-motion-recognition)
- responding to your voice [link](https://docs.edgeimpulse.com/docs/tutorials/end-to-end-tutorials/responding-to-your-voice)
- sound recognition [link](https://docs.edgeimpulse.com/docs/tutorials/end-to-end-tutorials/audio-classification)
- adding sight to sensors [link](https://docs.edgeimpulse.com/docs/tutorials/end-to-end-tutorials/image-classification)
- sensor fusion [link](https://docs.edgeimpulse.com/docs/tutorials/end-to-end-tutorials/sensor-fusion)

**Particle.io**

- particle.io serial log handlers [link](https://docs.particle.io/reference/device-os/api/logging/log-handlers/#community-log-handlers)
- particle.io softserial [link](https://docs.particle.io/reference/device-os/libraries/p/ParticleSoftSerial/)
- finding your device id [link](https://docs.particle.io/troubleshooting/guides/device-management/finding-your-device-id/)
- particle publish [link](https://docs.particle.io/reference/device-os/api/cloud-functions/particle-publish/)
- particle subscribe [link](https://docs.particle.io/reference/device-os/api/cloud-functions/particle-subscribe/)
- drv2605 photon lib [link](https://docs.particle.io/reference/device-os/libraries/a/adafruit-drv2605-photon/)
- teams: adding team members [link](https://docs.particle.io/getting-started/console/console/#adding-team-members)
- webhooks: overview [link](https://docs.particle.io/reference/cloud-apis/webhooks/)
- webhooks: integration area [link](https://docs.particle.io/integrations/webhooks/)
- webhooks: troubleshooting [link](https://docs.particle.io/troubleshooting/guides/build-tools-troubleshooting/troubleshooting-webhookintegration-issues/)
- webhooks: tutorial [link](https://github.com/rickkas7/particle-webhooks)
- i/o tone() function [link](https://docs.particle.io/reference/device-os/api/input-output-advanced/tone/)
- library for speakers [link](https://docs.particle.io/reference/device-os/libraries/s/speaker/)
- firebase tutorial [link](https://github.com/rickkas7/firebase_tutorial)
- "you're muted" demo [link](https://docs.particle.io/getting-started/machine-learning/youre-muted/) 

