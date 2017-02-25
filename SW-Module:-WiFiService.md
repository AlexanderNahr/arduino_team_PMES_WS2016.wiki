## Methods
**`void Init()`** Run in void setup(). Opens the SWSerial Connection

**`void Run(bool)`** Run in void loop() with parameter _true_. Starts the WiFiService routine. More Details in Section WiFi States.

**`bool String_Is_Complete()`** Run in void loop(). If a string was received then this Function returns true.  

**`String Read()`** Run in void loop(). Returns the last string recieved and sets the internal WiFi String Buffer one step back

**`String GetString(int n)`** Run in void loop(). Returns the string at position `n` of the WiFi String Buffer. Buffer has size 3, so beware of overflows!
  
**`void Debug_ShowAll()`** Run in void setup() or in void loop(). Shows all internals of the WiFiService Class for test and debugging purposes

## WiFi States   
![](https://github.com/myhamidi/Pictures/blob/master/WiFiService%20Modes%20V02.png)
  