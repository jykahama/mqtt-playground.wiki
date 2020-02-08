
Prototype done based on [ThingsBoard article on communicating with Arduino using MQTT](https://thingsboard.io/docs/samples/arduino/temperature/). Modified to use Arduino MQTT PubSubClient library directly.

Publishing works fine, subscriptions do not work, probably due to issue #40 in EspWifi project. Async AT command handling gets too difficult for the Wifi-library. [ Failure of MQTT PubSubClient : Asyncronous operations not supported](https://github.com/bportaluri/WiFiEsp/issues/40).

Alternative approach described in page [NativeModeWithESP8266](NativeModeWithESP8266).

To get the ESP8266 Board flashed had to do a bit of searching in the web. It seems that 8MB flash is not supported with latest prebuilt FW packages. Correct instructions for flashing the AT application was found in [AT instruction set document](https://www.espressif.com/sites/default/files/documentation/4a-esp8266_at_instruction_set_en.pdf), chapter "Downloading AT Firmware into the Flash". Even the README in the package seems to give faulty information about needed eagle bins. The latest FW I was able to use was version ESP8266_NONOS_SDK_V1.5.4_16_05_20.zip together with batch package ESP8266_NONOS_SDK_V1.5.4.1_patch_20160704.zip.


**References**

[ThingsBoard article on communicating with Arduino using MQTT](https://thingsboard.io/docs/samples/arduino/temperature/)

https://pubsubclient.knolleary.net/api.html

https://github.com/knolleary/pubsubclient/blob/v2.7/examples/mqtt_esp8266/mqtt_esp8266.ino

https://github.com/bportaluri/WiFiEsp

https://www.espressif.com/sites/default/files/documentation/4a-esp8266_at_instruction_set_en.pdf

