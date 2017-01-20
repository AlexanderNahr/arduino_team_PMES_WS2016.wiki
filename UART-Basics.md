**[UART](https://de.wikipedia.org/wiki/Universal_Asynchronous_Receiver_Transmitter)** (Universal Asynchronous Receiver/Transmitter) uses only two wires for serial communication, one wire for transmitting and one wire for receiving date.  Since UART transmit data asynchronously, ther is no wire for a clock signal.

![](https://i2.wp.com/www.circuitbasics.com/wp-content/uploads/2016/01/Introduction-to-UART-Basic-Connection-Diagram.png?resize=300%2C147)

The transmitting UART adds start and stop bits to the data packet being transferred. These bits define the beginning and end of the data packet so the receiving UART knows when to start reading the bits.When the receiving UART detects a start bit, it starts to read the incoming bits at a specific frequency known as the baud rate. Both UART devices must operate at about the same baud rate (max 10% deviation). 
 
UART transmits data is organized in packets. Each packet contains 1 start bit, 5 to 9 data bits (depending on the UART), an optional parity bit, and 1 or 2 stop bits:

![](https://i2.wp.com/www.circuitbasics.com/wp-content/uploads/2016/01/Introduction-to-UART-Packet-Frame-and-Bits-2.png?w=665)

The UART data transmission line is normally held at a high voltage level when it’s not transmitting data. To start the transfer of data, the transmitting UART pulls the transmission line from high to low for one clock cycle. When the receiving UART detects the high to low voltage transition, it begins reading the bits in the data frame at the frequency of the baud rate.  
The data frame contains the actual data being transferred. It can be 5 bits up to 8 bits long if a parity bit is used. If no parity bit is used, the data frame can be 9 bits long. In most cases, the data is sent with the least significant bit first.  
Bits can be changed by electromagnetic radiation, mismatched baud rates, or long distance data transfers. After the receiving UART reads the data frame, it counts the number of bits with a value of 1 and checks if the total is an even or odd number.  If the parity bit is a 0 (even parity), the 1 bits in the data frame should total to an even number and vice versa.  
To signal the end of the data packet, the sending UART drives the data transmission line from a low voltage to a high voltage for at least two bit durations.  

![](https://i1.wp.com/www.circuitbasics.com/wp-content/uploads/2016/01/Introduction-to-UART-Data-Transmission-Diagram-Transmitting-UART-Sends-Data-Packet-Serially-to-Receiving-UART.png?resize=1024%2C475)

Pictures and Text based on [www.circuitbasics.com](http://www.circuitbasics.com/)