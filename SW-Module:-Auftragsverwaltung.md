**FYI:** The german name "Auftragsverwaltung" is kept for this module because the name "Ordermanagement" is already occupied by an internal function in the Parser module. 

Description: 
* the module is able to start timer and increase timer value at each incoming order
* if maximum allowed orders from a client is reached -> no more orders accepted from this client
* the total registered orders, as well as the remaining time to process all orders, are tracked and are available as global
variables 
* session management is included (no orders from new client, until factory is busy)


**Public functions:**

* **bool NewClientDetected**(bool& LastClientSignedOut)

Function to be called in the state machine, if the state LOGIN_SUCCESSFUL is detected; the returned boolean parameter helps to decide, if the sign_in message received from the app really means a new client or is it simply the frequently sent sign_in message of the app (with the meaning: I am still here)


The LastClientSignedOut parameter tracks the logout activities of the client. If there is no client connect, this boolean variable is true, otherwise it is false.
* **String NewOrderRegistered(String& StringFromParser, int& Orders, int& Time);**
function to be called in the state machine, if the state ORDER_SUCCESSFUL is detected; the returned string can be forwarded directly to the App
The input variable StringFromParser is simply the copied string received as answer from the parser. 

**Constants in the development version vs. constants in the final version:**

Processing time for one order: NOW 30 (seconds)<-> FINAL 180 (seconds)

Max allowed orders from one client: NOW 5 <-> FINAL 20
