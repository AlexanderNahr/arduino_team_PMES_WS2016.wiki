**FYI:** The german name "Auftragsverwaltung" is kept for this module because the name "Ordermanagement" is already occupied by an internal function in the Parser module. 

Description: 
* the module is able to start timer and increase timer value at each incoming order
* if maximum allowed orders from a client is reached -> no more orders accepted from this client
* the total registered orders, as well as the remaining time to process all orders, are tracked and are available as global
variables 
* session management is included (no orders from new client, until factory is busy)
* inactivity time of a client is measured and after timeout the client is deconnected (pending!); this inactivity management 
relates only to orders! (example:if broadcasting is received periodically from the client, but no order is coming, client will be deconnected)

**Other information:**
* the module was tested with the Hercules tcp-client

**Public functions:**
* **void NewClientDetected**(); function to be called in the state machine, if the state CLIENT_CONNECT is detected
* **String NewOrderRegistered(int Orders, int Time);**; function to be called in the state machine, if the state ORDER_SUCCESSFUL is detected; the returned string can be forwarded directly to the App

**Constants in this development version vs. constants in the final version:**

Processing time for one order: NOW 30 (seconds)<-> FINAL 180 (seconds)

Activity timeout: NOW 10 (seconds) <-> FINAL not decided yet, proposal: 120 (seconds)

Max allowed orders from one client: NOW 5 <-> FINAL 20
