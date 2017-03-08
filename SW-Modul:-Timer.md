One timer block are necessary (originally there were two timers planned, but since the deconnection of a client initiated from the Wifly module could not be realized successfully, the second timer (the activity tracking timer) was not needed anymore).  
* The timer is tracking the time necessary for the factory to end all the pending orders. At each new incoming order the timer duration must be "lenghtened" with 3 minutes. The timer must be inactive, if no orders are received. 

Note:
Timers are not making part of the void loop. They are only activated there. They act independent of the actual running procedures. They work with interrupts and after the interrupt has been executed, the main loop is continued from its "last position before the interrupt". 

In this module the SimpleTimer.h header file was used, which offers some predefined timer control functions. 
 
A timer description has three parts:
* initialize 
* start/stop/resume 
* attached interrupt routine

The timer is integrated in two modules: the _"Auftragsverwaltung"_ and the _main_ have access to the timer. The _Parser_ and the _WifiService_ do not have any interraction with it. 

Global functions of the timer module:
* **void timerRuntime()**
    
    It is the procedure, where the timer will be activated/inactivated. The remaining time to process all registered orders is also updated (computed) in this procedure.

*  **bool setupTimer()**

    This function contains the main settings of the timer (cycle time, interrupt routine function declaration). It responds with true, if the setup was successful. The standard setting of such a timer is to be called repeatedly. To avoid this (because if there are no orders coming -> timer is not allowed to be active), the timer must be inactived. 

* **void FactoryTerminatedOneOrder()**

    This is the interrupt routine procedure of the timer. It contains all the actions to be called, if the time defined in the setup section is over. 

* **void AddStringToArray(String& NewString)**

  This procedure adds the newly registered order string to the internal order buffer (ring buffer). The decision to put this function into the timer module has the explanation, that the timer module is responsible for forwarding the orders to the factory. Therefore the order buffer is a local variable of the timer module. 


  

