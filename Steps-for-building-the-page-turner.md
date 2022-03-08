# Order the hardware
You need:
1. A ESP32-S2 DevKitC board (such as [this one](https://fr.aliexpress.com/item/1005003562720990.html))(some 15€)(not U version, which needs an external antenna)
1. 2 pedals (I've tried [these ones](https://fr.aliexpress.com/item/1005003795538215.html) but the click is too loud; I've ordered [these ones](https://fr.aliexpress.com/item/1005002721511815.html)(the double one), I'll let you know the result of my tests
1. A USB power bank (beware, it shouldn't be a power bank that turns off when it thinks nothing is connected: the consumption of the ESP32 is so low that the power bank turns off after few seconds)
1. 2 USB cables (one for powering up the ESP32 board, one for connecting to the tablet (classical cables for sync phones, USB micro B on one side, USB A on the other
1. An OTG adapter (like [this one](https://www.amazon.fr/gp/product/B08438NLXG)
1. A audio cable male/female with jack 3.5 plugs like [this one](https://www.amazon.fr/gp/product/B07DCXJ9S8)
1. Soldering stuff

# Prepare the software
Please refer to [Adafruit](https://learn.adafruit.com/adafruit-metro-esp32-s2/arduino-ide-setup-2) web site for setting up the Arduino IDE for ESP32-S2