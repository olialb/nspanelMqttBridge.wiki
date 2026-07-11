# Implementation notes

The project is written in Python and its meant to be run as a system service in a linux environment. This can be for example in an [openhHABian](https://www.openhab.org/docs/installation/openhabian.html) on a raspberry pi.


The project was tested with:

* Python 3.11
* Running on [openhHABian](https://www.openhab.org/docs/installation/openhabian.html) with Debian 12 (bookwarm)
* [openHAB](https://www.openhab.org/) 5.1.3 Release
* [Mosquitto](https://mosquitto.org/) MQTT Broker 2.0.11
* 3 NsPanels with [tasmota](https://tasmota.github.io/docs/) 15.4.0.2 and 15.5.0.1 "for NSpanel" and [emulatíon based on Nexion Editor](https://github.com/ticaki/ioBroker.nspanel-lovelace-ui/wiki/NSPanel-Nextion-Editor)
* nspanel nexion HMI version 53 (latest jobr99) and HMI 5.1.1 (latest ticaki)

The project will very likely run with many other versions. If you obsorve any issue feel free to raise an issue on [GitHub](https://github.com/olialb/nspanelMqttBridge/issues).
