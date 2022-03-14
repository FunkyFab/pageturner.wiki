# My ESP32 works initially well, but it stops after a while. Why?
Some batteries stop when they think nothing is connected. And the ESP32 takes so little amps that the battery may think that nothnig is connected.

# Why the hell such a complicated code? Couldn't it be more simple?
Yes it could. But, for the same reason as for the previous question, if Wifi is turned off on my ESP32, the device take some little amps that the battery stops. And that's not the case when the Wifi is up (draining more current).
I wanted the device to operate as quickly as possible when plugged in. That's the reason why there's multitasking: the device can start reacting to the pedals, and go on with Wifi initialization. With that approach, the device is ready in 500ms whereas the Wifi si ready few seconds after.
Then, with Wifi up, I decided I would have OTA (Over The Air) updates possible (new programs can be uploaded to the ESP32 through the network, and not the USB cable).