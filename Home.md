hcc-esp8266: MQTT Edge Device Firmware
==

Before anything else: make sure you check [[Hardware Compatibility Notes]].

***

A few useful links:

- Home Climate Control project ([home](http://homeclimatecontrol.com/), [GitHub](https://github.com/home-climate-control/dz))  - these two will be tightly related, but loosely coupled, for the foreseeable future.
- [hcc-esp32](https://github.com/home-climate-control/hcc-esp32) - a higher entry threshold, but more advanced implementation on [ESP32](https://en.wikipedia.org/wiki/ESP32). As of April 5 2020, the functionality is identical, but `hcc-esp32` follows a more robust development path ([ESP-IDF](https://github.com/espressif/esp-idf)) and will be developed ahead of this project. Still, if all you need is an MQTT temperature sensor, this is the one you need.
- [Arduino IDE for ESP8266](https://github.com/esp8266/Arduino) - the starting point if you want to make this project operational.
- Supported hardware:
  - Just [1-Wire](https://en.wikipedia.org/wiki/1-Wire) at this point. Stay tuned, more is coming.