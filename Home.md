
# NSPanel MQTT bridge to [openHAB](https://www.openhab.org/) - Wiki
This project implements a bridge between a NSPanel with lovelace ui installed and [openHAB](https://www.openhab.org/) REST API

![image](images/network-architecture.png)

You can define differnd cards to show and change the state of openHAB items. The configuration is done on yaml files similar to the [openHAB](https://www.openhab.org/) UI.

## Examples

![image](images/ExampleScreensaverMini.jpg)
![image](images/ExampleCardQRWIfiMini.jpg)
![image](images/ExampleCardPowerMini.jpg)
![image](images/ExampleCardCardMini.jpg)
![image](images/ExampleCardMediaMini.jpg)
![image](images/ExampleCardThermoMini.jpg)
![image](images/ExampleGridCardMini.jpg)
![image](images/ExampleGridCard2Mini.jpg)
![image](images/ExampleGridCard3Mini.jpg)
![image](images/ExampleScreensaver2Mini.jpg)
![image](images/ExampleCardAlarmMini.jpg)
![image](images/ExampleLightPopup2wheelMini.png)
![image](images/ExampleLightPopUp3mini.jpg)
![image](images/ExampleScreensaver3Mini.png)
![image](images/ExamplePopupShutter2Mini.png)
![image](images/ExampleCardThermo2Mini.png)
![image](images/ExamplePopupTimerSetMini.png)
![image](images/ExampleCardDepartures2Mini.png)
![image](images/ExampleCardSupervision2Mini.png)

**Highlight features:**

* Full control of [openHAB](https://www.openhab.org/) Items over the [nspanel-lovelace-ui](https://github.com/jobr99/nspanel-lovelace-ui)in your NsPanel flashed with tasmota. As an alternative you can use [ticaki/ioBroker.nspanel-lovelace-ui](https://github.com/ticaki/ioBroker.nspanel-lovelace-ui). The changes in this fork are for for EU panels only.
* Dynamic configuration of [nspanel-lovelace-ui](https://github.com/jobr99/nspanel-lovelace-ui) pages over yaml files.
* Support of multiple panels in different rooms with individual start pages and screensavers.
* Control the content of your panel with [openHAB](https://www.openhab.org/) rules (switch between cards, show warnings, lock the panel in your absense, set screen and screensaver brightness,...)
* Show puplic transport departures for all stations in germany based on [opendata-oepnv.de](https://www.opendata-oepnv.de/ht/de/willkommen) with the special card type: *cardDepartures*

**Bonus features:**
* Translation of the UI elements in your prefered language with the translate.json file (see section [Translation](translation)).
* Control of the overall look and feel with skin.json file (see section [Skin](skin)). For example: Used standard icons, weather to icon mapping etc.

**Installation:**

Please note, that the correct topic configuration in tasmota is important that the bridge is working correctly! Follow the instruction [here](Preparation). After that please do the [installation](Installation) of the bridge.