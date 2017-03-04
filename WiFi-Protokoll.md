# Protokollnachrichten

## Anmeldung
Mit dieser Nachricht identifiziert das Arduino eine verbundene App. 
Die Nachricht wird zyklisch gesendet um zu bemerken wann ein Client vom System getrennt wurde.
Default passwort ist ___ilias2017___.

Sender:App
Empfänger Arduino
Zykluszeit: < 5s oder Logout
Beispiel: [SIGN_IN%password"]
Parameter: Passwort (default: ilias2017)
***
Mit dieser Nachricht quitiert das Arduinosystem erfogreiche Anmeldung eines Apps im System.
Sender: Arduino
Empfänger App
Parameter1: Offene Bestellungen im System
Parameter2: Restzeit [s] um offene Bestellungen abzuarbeiten.
Zykulszeit: Nach Anmeldung
Nachricht: [SIGN_IN_RS%Parameter1%Parameter2%SUCCESSFUL]
