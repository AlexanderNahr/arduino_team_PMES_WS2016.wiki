### Wifly General

![](https://github.com/myhamidi/Pictures/blob/master/Wifly%20klein.png)
***
### Wifly Modes
[**Ad hoc**](https://en.wikipedia.org/wiki/Wireless_ad_hoc_network) mode is supported for firmware versions before 4.0 and is entered when GPIO9 (3.3V) is high at power up.   
Ad Hoc mode is created with the follogwing settings: 
 
**SSID:**       WiFly-GSX-XX, where XXis the final two bytes of the devices MAC address   
**Channel:**   1   
**DHCP:**      Off   
**IP address:** 169.254.1.1   
**Netmask:**   255.255.0.0   


[**Soft Acccess Point**] (https://en.wikipedia.org/wiki/SoftAP) mode is supported from firmware version 4.0 and higher and is entered when GPIO9 (3.3V) is high at power up (same as Ad hoc mode).
SoftAP mode is created with the follogwing settings: 
 
**SSID:**       WiFly-EXZ-XX, where XXis the final two bytes of the devices MAC address   
**Channel:**   1   
**DHCP:**      Enabled   
**IP address:** 1.2.3.4  
**Netmask:**   255.255.0.0   
**Gateway:** 1.2.3.4

**Circuit for Ad hoc / SoftAP mode:**

![] (https://github.com/myhamidi/Pictures/blob/master/Aufbau%20-%20SoftAP%20mode.png)

***

### Communication with the Wifly module

**Wireless Communication via telnet**

**Communication via UART**

***
### Pin Assignment
![](https://github.com/myhamidi/Pictures/blob/master/Xbee%20Breakout%20Pinbelegung.png)
