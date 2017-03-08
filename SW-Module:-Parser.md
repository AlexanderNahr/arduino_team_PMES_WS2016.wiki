[08.03.2017 Izabella Sandor]

The parser has two accessible functions:
*  **states RunParser(byte& Orders, int& RemainingTime);**
   This functions returns a state datatype, which can be used to control the main state machine. 
   The state datatype is defined in common.h. Example: STATE= LOGIN_SUCCESSFUL if the SIGN_IN command was received from the app together with the correct password.

   Orders = actual number of registered orders in the system. Should be a global variable of the Timer class.
   
   RemainingTime = time needed from NOW to process all registered orders. It should be a global variable of the Timer class.  
   

*  **String Get_String_from_Parser();**
   This function returns the string, which will be then sent to the App. Example: [SIGN_IN_RS%3%487%SUCCESSFUL]\n 
   
   Note! In case of the Sign-out mechanism the returned string is an empty string.

