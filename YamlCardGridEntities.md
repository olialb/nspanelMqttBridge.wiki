# Card type *cardEntities*, *cardGrid*, *cardGrid2* and *cardGrid3*
The card types *cardEntities*, *cardGrid* and *cardGrid2* are the main card types to show the state of *ohItems*. You can alos change the states of an item over them. All are configured in the same way.

*cardEntities* shows a list of maximal 4 slots:

![image](images/ExampleEntitiesCard.jpg)

*cardGrid* shows a grid of 2x3 slots, *cardGrid2* a grid of 2x4 slots and *cardGrid3* a grid of 2x2 slots.

There is one additonal card attribute to control the size of the icons in grid cards:
| card attribute | default value from skin file | optional / Mandetory | Description |
|--- |--- |--- |---
|iconSize | large | O | icon size: *small*, *medium-no-icons*, *medium*, *large* (for the fonts 1,2,3,4 from here [UI fonts](https://github.com/joBr99/nspanel-lovelace-ui/wiki/cardgrid-entity-parameter#angaben-f%C3%BCr-label))

Example cardGrid:

![image](images/ExampleGridCard.jpg)

Example cardGrid2 with *medium* size icons:

![image](images/ExampleGridCard2.jpg)

Example cardGrid3 with *medium* size icons:

![image](images/ExampleGridCard3.jpg)


<font color="red">Note: </font> *cardGrid3* is only supported in alternative HMI from [fork ioBroker.nspanel-lovelace-ui](https://github.com/ticaki/ioBroker.nspanel-lovelace-ui/tree/main) for EU panels.

