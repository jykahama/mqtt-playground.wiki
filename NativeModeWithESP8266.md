
As described in an issue report on Arduino Wifi ASP library repository  [Failure of MQTT PubSubClient : Asyncronous operations not supported](https://github.com/bportaluri/WiFiEsp/issues/40), the AT command handling may be too difficult for communication with MQTT broker.

Commenter advertised his demo about using ESP WiFi board as network protocol gateway (https://github.com/Hami24/ArduinoIoT).
This seems like a good way, only actual data needs to be transferred over software serial port between arduino and WiFi board. Maybe JSON packages could work as an interface...

