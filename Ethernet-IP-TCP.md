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

The actual data (e.g. "*HELLO*") sent via TCP is trasmitted with additional information to make the TCP protocol work (and the lower level protocols). The  data (e.g. "*HELLO*") and TCP protocol information is inside the IP protocol and 'seen' as IP data. The IP frame again is part of the data frame inside the Ethernet message.    

So in total a message received via TCP will start with:   
1. Ethernet protocol bytes (MAC Destination, MAC Source, ...)   
2. IP protocol bytes (IP Destination, IP source, ...). _From the Ethernet protocol perspective actual data starts from here_   
3. TCP protocol bytes (Port Destination, Port source, ..).   
4. The actual data ("*HELLO*")    

Snapshot of a Ethernet / IP / TCP message (with WireShark) from PC to WiFly module:
![](https://github.com/myhamidi/Pictures/blob/master/WireShark%20Protocol%20Snapshot.png)
