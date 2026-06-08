# *ohItem* slot type *switch*
The *switch* type shows the state of the switch. By clicking on it, you can switch the state ON and OFF in openHAB.

Example 1:
```yaml
    ...
    slots:
      - class: ohItem
        type: switch
        text: =itemState
        item: Switch_Kugellampe
        icon: lamp
        iconColor: ON=red,OFF=grey
```

For example in *cardGrid*:
![image](images/ExampleSwitchGridOn.png)
![image](images/ExampleSwitchGridOff.png)

For example in *cardEntitie*:
![image](images/ExampleSwitchEntities.png)

