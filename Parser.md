[24.02.2017 Izabella Sandor]

The parser has two accessible functions:
*  **int RunParser(String ReceivedString,int Orders, int RemainingTime);**
   This functions returns an integer value, which can be used to control the main state machine. 
   
   ![](http://imgur.com/0NzZ3pd)
   http://imgur.com/0NzZ3pd

   ReceivedString = the  output of the Wifiservice. 

   Orders = actual number of registered orders in the system. Should be a global variable. Not implemented yet (Orders=0).
   
   RemainingTime = time needed from NOW to process all registered orders. It should be a global variable. Not implemented    yet (RemainingTime=0)
   

*  **String Get_String_from_Parser();**
   This function returns the string, which will be then sent to the App. Example: [SIGN_IN_RS%3%487%SUCCESSFUL]\n 
   
   Note! In case of the Sign-out mechanism the returned string is the received string itself (because there 
   is no answer defined to the App).

Open tasks:
* Timers are not integrated
* Error message is missing
