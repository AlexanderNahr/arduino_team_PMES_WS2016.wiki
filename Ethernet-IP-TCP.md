# Basics

##Ethernet  
**[Ethernet](https://de.wikipedia.org/wiki/Ethernet)** is a communication protocol at the physical and the data link layer and defined for use in a network with multiple participants who can communicate with each other. Therefore every participant in the network has a unique address, the so called [MAC](https://de.wikipedia.org/wiki/MAC-Adresse) (Media-Access-Control) address.   

A MAC address is 6 bytes long to provide enough address combinations for (hopefully) all devices in the world. Every ethernet message broadcasted to the network starts with a destination MAC address (to which participant in the network the message shall go) followed by the address where the message is from (which is the device that is sending the message at this moment). Then comes the actual data followed by a CRC at the end.    

##IP

see here: **[IP - Elektronik Kompendium](http://www.elektronik-kompendium.de/sites/net/0811271.htm)**
##TCP
see here: **[TCP - Elektronik Kompendium](http://www.elektronik-kompendium.de/sites/net/0812271.htm)**

## Data frame

Aufbau of a Ethernet / IP / TCP message (simplified and not complete):
![](https://github.com/myhamidi/Pictures/blob/master/Eth-IP-TCP.png)


Snapshot of a Ethernet / IP / TCP message (with WireShark):
![](https://github.com/myhamidi/Pictures/blob/master/WireShark%20Protocol%20Snapshot.png)

PS: The information given here are simplified and not complete to get the basic understanding how the protocols work