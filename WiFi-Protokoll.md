# Protokollnachrichten

## Anmeldung
Mit dieser Nachricht identifiziert das Arduino eine verbundene App. 
Die Nachricht wird zyklisch gesendet um zu bemerken wann ein Client vom System getrennt wurde.
Default passwort ist ___ilias2017___.

[SIGN_IN_RS%Para1%Para2%Para3]

Sender: App
Empfänger Arduino
Parameter1: 
Zykluszeit: < 5s oder Logout
Beispiel: [SIGN_IN%password"]
Parameter: Passwort (default: ilias2017)
***
Mit dieser Nachricht quitiert das Arduinosystem erfogreiche Anmeldung eines Apps im System.
[SIGN_IN_RS%Para1%Para2%Para3]
Sender: Arduino
Empfänger App
Parameter1: Offene Bestellungen im System
Parameter2: Restzeit [s] um offene Bestellungen abzuarbeiten.
Parameter3: Status [SUCCSESSFUL, PW_WRONG, EXT_ORDER]
Zykulszeit: Nach Anmeldung
Nachricht: [SIGN_IN_RS%3%402%Parameter3]
