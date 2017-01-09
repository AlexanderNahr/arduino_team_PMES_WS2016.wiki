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
Run the Wifly module in SoftAP mode. You should see a open Wi-Fi network "Wifly-EZX-XX" and be able to connect to it. 
When connected, we can communicate with the Wifly module via [**telnet**] (https://de.wikipedia.org/wiki/Telnet) (ensure telnet is enabled on your PC). Just type into the cmd window:   
`telnet 1.2.3.4 2000 `  

Press enter and you should get the response messsage `*HELLO*` from the Wifly module:
![](https://github.com/myhamidi/Pictures/blob/master/telnet%20-%20HELLO.PNG)  

Now you can start to configure the Wifly module wirelessly. As the module is initially in data mode, you have to make the Wifly module switch to configuration mode by pressing `$$$` (no enter needed). The Wifly module responses with `CMD` to indicate it is now in configuration mode. To exit the configuration mode type in `exit` and then enter, the Wifly module will respond with `EXIT`.


**Communication via (SW) UART**   
Communication to the Wyfly module is possible via UART on Pins (2) Tx and (3) Rx on the WiFly XBee Breakout. Communication with the Arduino can be established via the Arduino UART serial interface on Arduino Pins (0) and (1), yet this interface is already used for USB communication and you can not use the interface for UART and USB communication at the same time.   
If you want to establish a communication to the WiFly module and be able to communicate with the Arduino Board at the same time, the UART interface has to be shifted to other Pins of the Arduino board. The SW will then create a UART communication on those Pins (= SW UART).   
We also need to convert the logic level voltage. The WiFly module (incl. the UART interface) works with 3.3 V, whereas the Arduino Board I/O Pins work with 5 V. This can be solved with a voltage divider circuit or more convenient with a logoc level converter (for 2-6 € on amazon/ebay). So for SW UART communication with the WiFly we need the following circuit:
![](https://github.com/myhamidi/Pictures/blob/master/Aufbau%20-%20sw%20uart.png)

***
### Pin Assignment
![](https://github.com/myhamidi/Pictures/blob/master/Xbee%20Breakout%20Pinbelegung.png)
