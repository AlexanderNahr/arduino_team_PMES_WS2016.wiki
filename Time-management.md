The running time must be monitored and two timer blocks are necessary. 
* The **first** is following the time necessary for the factory to end all the pending orders. At each new incoming order the timer duration must be "lenghtened" with 3 minutes. The timer must be inactive, if no orders are received. 
* The **second** timer is triggered (activated) only if there were too many failed connection trials registered (ARDUINO_ACK_RETRY_TIMEOUT) (the timeout duration is not decided yet).

Note:
Timers are not making part of the void loop. They are only activated there. They act independent of the actual running procedures. They work with interrupts and after the interrupt has been executed, the main loop is continued from its "last position before the interrupt". 

In the example TIMER_EXAMPLE.ino (see Code!) the header file TimerOne.h was used. In order to test the code, attach/install the header file (dowload here : http://playground.arduino.cc/Code/Timer1). The example imitates the ARDUINO_ACK_RETRY_TIMEOUT procedure. The number of failed connections is however simplified with a simple counter increment. Important is to be able to control the start position (starting time) of the timer. The default setting starts the timer at the programm beginning (=supply connection of the board). This must be modified to start the timer only at a certain event (in this case: in the yes-branch of the if-condition: too many failed connections?). In the example the timer block parts are separated from the main code (see comments).  

A timer description usually has three parts:
* initialize (see TIMER BLOCK 0)
* start/stop/resume (see TIMER BLOCK 1 and 2)
* attached interrupt routine(see TIMER BLOCK 3)

The two necessary timer blocks can be built on a very similar way. See picture below:
![](http://i.imgur.com/Klja302.jpg)

Still open task: activating two timers (for example timer1 and timer2) in the same Arduino program