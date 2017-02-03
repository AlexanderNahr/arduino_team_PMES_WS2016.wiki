# Basics

##Ethernet  
**[Ethernet](https://de.wikipedia.org/wiki/Ethernet)** is a communication protocol at the physical and the data link layer and defined for use in a network with multiple participants who can communicate with each other. Therefore every participant in the network has a unique address, the so called [MAC](https://de.wikipedia.org/wiki/MAC-Adresse) (Media-Access-Control) address. Note that a PC can have more than one MAC, as it can have multiple LAN or WLAN devices.   

A MAC address is 6 bytes long to provide enough address combinations for (hopefully) all devices in the world. To ensure that there are not two devices existing with the same MAC address, the first three bytes are assinged to the device producer and the prodution company ensures for its produced devices unique MAC addresses with the other three bytes.   

Every ethernet message broadcasted to the network starts with a destination MAC address (to which participant in the network the message shall go) followed by the address where the message is from (which is the device that is sending the message at this moment). Then comes the actual data followed by a CRC at the end. We can now use this and put some informatino inside the Ethernet data frame to communicate. In practice also additional higher level protocols are defined (e.g. for the Internet) which are placed within the data frame, e. g. IP and TCP.    

FYI: As mentioned at the gbeginning, Ethernet defines rules at the physical communication layer, i. e. for the HW, Cables, etc which can be used for Ethernet.

##IP

see here: **[IP - Elektronik Kompendium](http://www.elektronik-kompendium.de/sites/net/0811271.htm)**
##TCP
see here: **[TCP - Elektronik Kompendium](http://www.elektronik-kompendium.de/sites/net/0812271.htm)**

## Data frame

Aufbau of a Ethernet / IP / TCP message (simplified and not complete):
![](https://github.com/myhamidi/Pictures/blob/master/Eth-IP-TCP.png)


Snapshot of a Ethernet / IP / TCP message (with) WireShark:
![](https://github.com/myhamidi/Pictures/blob/master/WireShark%20Protocol%20Snapshot.png)

PS: The information given here are simplified and not complete to get the basic understanding how the protocols work