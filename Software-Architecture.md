#Communications Overview
![](http://i.imgur.com/drcc3FW.png)

[Block Diagram Version Feb 21, 2017 ](http://i.imgur.com/ptFoVyI.png)

#Module
| Modul | Beschreibung | Dateien |
| ------------- | ------------- | ------------- |
| Main Modul| Main processing/Auswertung der eingehenden und ausgehenden Nachrichten. Initiieren von Aktionen. | Main.ino |
| Class WiFlyService | receive / send strings from / to wifly module, setup arduino software UART, configure WiflyModule, provide functions to access sent strings| WiFiService.cpp <br> WiFiService.h |
| Class Parser | Interpret string received from Wifly module | Parser.cpp <br> Parser.h |
| Class Auftragsverwaltung| Manage Orders received and send them to factory in time | Auftragsverwaltung.cpp <br> Auftragsverwaltung.h |
| Module Timer | Setup timer, Issue timer interrupts, Set timer variables for main loop | driver_timer.c <br> driver_timer.h |
| Module Common | Enthaelt globale Variablen/Definitionen die keinem anderne Modul zugeordnet werden koennen. E.g. SUCCESS / FAILURE | common.h |

#Module Data Flow & Connections
![](http://i.imgur.com/R6eEMzn.png)
[Architecture Version Feb 19, 2017](http://i.imgur.com/T7Vrb13.png)

[Architecture Version Jan 9, 2017](http://i.imgur.com/R4yI4s9.png)

## SW Ablaufdiagramm
![](https://github.com/myhamidi/Pictures/blob/master/SW%20Ablaufdiagramm.png)
