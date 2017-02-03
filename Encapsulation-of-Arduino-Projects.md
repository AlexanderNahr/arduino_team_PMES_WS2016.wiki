# Info Arduino Compilation
[General Info Arduino Compilierung](https://www.arduino.cc/en/Hacking/BuildProcess)

# Including a NEW file 
The easiest Way to include another NEW File the Arduino Project is through the Arduino IDE. Open the main sketch in the Arduino IDE. In the top right cornern you'll see a downwards pointing arrow -> select 'New Tab' or press 'Ctrl+Shift+N' on your keyboard. Choose a filename (e.g. driver_timer.h). It is important for us to include the file extension. Valid extensions are: .h or .cpp. Now you can follow the "normal" #include procedure. If no file extension is included the file is considered to be a .ino extension. That means it will compile without #include. For our purposes this is not desired. Visibility is key.

# Including EXTERNAL Libraries
Important: Putting external libraries in an underlying folder is NOT possible. Either put them in the same directory as the main sketch (1) or use the following procedure (2)

* Close the Arduino IDE
* Navigate to the {Arduino}\hardware\libraries directory
* Create a subdirectory.  I suggest something like MyCommon.
* In the new subdirectory, create a header file.  I suggest something like MyCommon.h.
* Open the new header file, edit it as you wish, and save it
* Open the Arduino IDE
* Create or open a Sketch
* Add a #include to the top of the Sketch that references your new include file
* [Source](http://forum.arduino.cc/index.php?topic=37371.0)

For our purposes (1) is desired. This makes sharing the code easier since dependent code is within our git repo and not distributed on local machine.