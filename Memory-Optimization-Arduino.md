Since we encountered memory issues with using the [Arduino String Class](https://www.arduino.cc/en/Reference/StringObject) this section will collect ideas on how to optimize our code memory wise.

Arduino UNO board is **2k bytes SRAM** (dynamic memory) for variables and run time storage.** Program Memory is 32k bytes** and this is where our code resides. 

2k bytes memory may sound a lot but if we look at our string protocol this vanishes quickly. Our longest message that we need to receive and process is 142 bytes long e.g. 

`[ORDER%ilias2017%20;1;00244;00244;00244;00244;00244;00244;00244;00244;00244;00244;00244;00244;00244;00244;00244;00244;00244;00244;00244;00244]`

Since our code heavily uses 'pass by value' instead of 'pass by reference' this cause re-allocation of memory every time we 'return' a string.

### **Many useful tips for memory optimization can be found here:** [Optimizing SRAM] (https://learn.adafruit.com/memories-of-an-arduino/optimizing-sram)



