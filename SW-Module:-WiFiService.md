## Methods
**`void Init()`** Run in void setup(). Opens the SWSerial Connection

**`void Run(bool)`** Run in void loop() with parameter _true_. Starts the WiFiService routine. More Details in Section WiFi States.

**`void Send(String str)`** Run in void loop(). Sends the String _str_ to the SWSerial Interface on Pins 10,11

**`void SendtoExternal(String str)`** Run in void loop(). Sends the String _str_ to the SWSerial Interface on Pins 8,9


**`bool String_Is_Complete()`** Run in void loop(). If a string was received then this Function returns true.  

**`String Read()`** Run in void loop(). Returns the last string recieved and sets the internal WiFi String Buffer one step back

**`String GetString(int n)`** Run in void loop(). Returns the string at position `n` of the WiFi String Buffer. Buffer has size 3, so beware of overflows!
  
**`void Debug_ShowAll()`** Run in void setup() or in void loop(). Shows all internals of the WiFiService Class for test and debugging purposes

## WiFi States   
![](https://github.com/myhamidi/Pictures/blob/master/WiFiService%20Modes%20V02.png)

## WiFi Service Debugging
The class has two mechanisms implemented for fault detection and debugging:
* `DEBUG_MODE `: In the .cpp file in line 14 the Debug Mode function is active. It continously prints out in which mode/state the WiFiService class is in the current loop of the main .ino. This function can be deactivated by setting line 14 to a comment.   

* `void Debug_ShowAll()`: A public member of the WiFi Service class. It provides most of its internal information to the SerialMonitor.

## Known Bugs
none
  