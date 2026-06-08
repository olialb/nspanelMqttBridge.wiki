# Card type *screensaver2*
A *screensaver2* is similar to [sceensaver](YamlScreensaver) but has more weather forcast slots and 6 attitonal item slots.

The *screensaver2* card can have up to 6 slots

| Slot number | slot type| default value | optional / Mandetory | Description |
|--- |--- |--- |--- |---
| 1 | openwathermap | empty | O | Current weather information
| 2-4 | openwathermap |empty| O | 3 weather forcasts for near future without time stamp
| 5-10 | openwathermap |empty| O | 6 weather forcasts with time stamp
| 11-15 | all status item types |empty| O | 5 slots with different openhab item status. Note: There is an issue in the current HMI implementation of lovlace UI. The button event is send twice when you click on one of this items. That means the state of the item in openHAB is toggled twice (for example OFF -> ON -> OFF)!


![image](images/ExampleScreensaver2.jpg)
