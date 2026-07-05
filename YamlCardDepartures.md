# Card type *cardDepartures*
A *cardDepartues* can show a departure schedule of a puplic transport station in germany. Its based on [opendata-oepnv.de](https://www.opendata-oepnv.de/ht/de/willkommen). The schedule is updated every minute.

**Note**: This card type is only supported in [ticaki/ioBroker.nspanel-lovelace-ui](https://github.com/ticaki/ioBroker.nspanel-lovelace-ui) for EU panels, because its based on the cardSchedule in this HMI which is able to show up to 6 entries.

The *cardDepartures* has the following card attributes

| card attribute | default value from skin file | optional / Mandetory | Description |
|--- |--- |--- |---
| station |	- | M | Defines the ÖPNV station: *Place,Station* |

*Place* is usually the city or a shortcut of the city where the station is located. *Station* is the name of the ÖPNV station. Examples:

* *F,Hbf*: Frankfurt am Main Hauptbahnhof
* *B,Wittenbergplatz*: Berlin Wittenbergplatz
* *Wupperthal,Kluse*: Schwebebahn station "Kluse" in Wuppertal

Example yaml:
```yaml
- name: MyDepartures
    title: Wuppertal, Kluse
    type: cardDepartures
    station: Wuppertal,Kluse
```

![image](images/ExampleCardDepartures.png)

![image](images/ExampleCardDepartures2.png)


