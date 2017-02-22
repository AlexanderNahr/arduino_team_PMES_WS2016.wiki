#Communications Overview
![](http://i.imgur.com/drcc3FW.png)

[Block Diagram Version Feb 21, 2017 ](http://i.imgur.com/ptFoVyI.png)

#Module
| Modul | Beschreibung | Dateien |
| ------------- | ------------- | ------------- |
| Main Modul| Main processing/Auswertung der eingehenden und ausgehenden Nachrichten. Initiieren von Aktionen. | main.c |
| Wifi Driver | Funktionen zum starten / stoppen des Wifi Netzwerkes / Access Points \n Bauen der Wifi Pakete | driver_wifi.c <br> driver_wifi.h |
| Wifi Protokoll | Enthaelt unsere Protokoll Definitionen und Funktionen welche die Daten aus einem Wifi Paket in interne Buffer uebersetzen | driver_wifi_protocol.c <br> driver_wifi_protocol.h |
| UART Driver | UART Konfiguration !!! Unsicher was die restlichen Funktionen angeht !!! |  |
| ISR Driver | Interrupt Service Routine welche Wifi Pakete/UART Pakete empfaengt/sendet und timer zum Programm-Ablauf bereit stellt | driver_interrupts.c <br> driver_interrupts.h |
| Common | Enthaelt globale Variablen/Definitionen die keinem anderne Modul zugeordnet werden koennen. E.g. SUCCESS / FAILURE | common.h |

#Module Data Flow & Connections
![](http://i.imgur.com/R6eEMzn.png)
[Architecture Version Feb 19, 2017](http://i.imgur.com/T7Vrb13.png)

[Architecture Version Jan 9, 2017](http://i.imgur.com/R4yI4s9.png)


