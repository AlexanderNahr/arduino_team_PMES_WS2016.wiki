# Basics

##Ethernet  
**[Ethernet](https://de.wikipedia.org/wiki/Ethernet)** is a communication protocol at the physical and the data link layer and defined for use in a network with multiple participants who can communicate with each other. Therefore every participant in the network has a unique address, the so called [MAC](https://de.wikipedia.org/wiki/MAC-Adresse) (Media-Access-Control) address.   

A MAC address is 6 bytes long to provide enough address combinations for (hopefully) all devices in the world. Every ethernet message broadcasted to the network starts with a destination MAC address followed by the address where the message is from . Then comes the actual data followed by a CRC at the end. The Ethernet data frame can also be filled by higher level protocols as IP and TCP.

##IP

see here: **[IP - Elektronik Kompendium](http://www.elektronik-kompendium.de/sites/net/0811271.htm)**
##TCP
see here: **[TCP - Elektronik Kompendium](http://www.elektronik-kompendium.de/sites/net/0812271.htm)**

## Data frame

Aufbau of a Ethernet / IP / TCP message (simplified and not complete, right click "open picture in new window" to enlarge):
![](https://github.com/myhamidi/Pictures/blob/master/Eth-IP-TCP.png)


Snapshot of a Ethernet / IP / TCP message (with WireShark) from PC to WiFly module:
![](https://github.com/myhamidi/Pictures/blob/master/WireShark%20Protocol%20Snapshot.png)

PS: The information given here are simplified and not complete