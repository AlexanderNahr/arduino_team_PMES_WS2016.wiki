The running time must be monitored and two timer blocks are necessary. 
* The **first** is following the time necessary for the factory to end all the pending orders. At each new incoming order the timer duration must be "lenghtened" with 3 minutes. The timer must be inactive, if no orders are received. 


Note:
Timers are not making part of the void loop. They are only activated there. They act independent of the actual running procedures. They work with interrupts and after the interrupt has been executed, the main loop is continued from its "last position before the interrupt". 

A timer description usually has three parts:
* initialize (see TIMER BLOCK 0)
* start/stop/resume (see TIMER BLOCK 1 and 2)
* attached interrupt routine(see TIMER BLOCK 3)

