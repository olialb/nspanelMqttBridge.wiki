# Preparation of your NsPanel
Just follow the installation [guide of](https://docs.nspanel.pky.eu/prepare_nspanel/#upload-berry-driver-to-tasmota) of [joBr99](https://github.com/joBr99) on his page [here](https://docs.nspanel.pky.eu/prepare_nspanel/#upload-berry-driver-to-tasmota).

> **_NOTE:_** Keep in mind that this installation will change the nexion firmware of you panel. You can not revert this change, because the original nexion image is not available as public download.

Configure mqtt in tasmota. In this installation guide was the tasmota mqtt setup done like in the following screenshot.

> **_NOTE:_** Command topic and result topic should be in the same base topic path. That means you need to adapt the default *Full Topic* configuration in tasmota and remove the *%prefix%* from the path!


![image](images/TasmotaMqttSettingSmall.png)
