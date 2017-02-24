[24.02.2017 Izabella Sandor]

The parser has two from outside accessible functions:
*  **int RunParser(String ReceivedString,int Orders, int RemainingTime);**
   This functions returns an integer value, which can be used to control the main state machine. 
   
  ![](http://imgur.com/a/9zYvo)

   ReceivedString = the  output of the Wifiservice. 
   Orders = actual number of registered orders in the system. Should be a global variable. Not implemented yet (Orders=0).
   RemainingTime = time needed from NOW to process all registered orders. It should be a global variable. Not implemented yet 
                   (RemainingTime=0)
   

*  **String Get_String_from_Parser();**
   This function returns the string, which will be then sent to the App. Example: [SIGN_IN_RS%3%487%SUCCESSFUL]\n 
   
