# *ohItem* slot type *shutter*
The *shutter* type shows the state of an openHAB Rollershutter item. By default it shows controls for UP/DOWN and STOP of the Rollershutter:

| Slot attribute | default value | optional / Mandetory | Description |
|--- |--- |--- |---
| shutterControls |*enable\|enable\|enable* |O| defines if the controls "UP\|STOP\|\DOWN" are enabled or disabled for the Rollershutter |
| tiltItem |disabled | O | Optional tilt Dimmer item for Blinds with tilt function |
| tiltControls |*enable\|enable\|enable* | O | defines if the controls "UP\|STOP\|\DOWN" are enabled or disabled for the tilt function of the shutter |

Example:
```yaml
    ...
    slots:
      - class: ohItem
        type: shutter                    #lovelace ui field type
        text: Rolladen                   #Text shown in first field
        item: Rollershutter_Wintergarten #Must be a Rollershutter item in openHAB!
        shutterControls: enable|enable|enable
        tiltItem: Rollershutter_Wintergarten_tilt
        tiltControls: enable|enable|enable
```
In *cardEntities*:
![image](images/ExampleShutterEntity.png)

In *cardGrid*:
![image](images/ExampleShutterGrid.png)

There is a popup card opening when you click on the item. You can also control which of the UP/DOWN/STOP controls are enabled:

![image](images/ExampleShutterPopup2.jpg)

Same without tilt item:

![image](images/ExampleShutterPopup.jpg)

