# Protokollnachrichten

## Anmeldung
Mit dieser Nachricht identifiziert das Arduino eine verbundene App. 
Die Nachricht wird zyklisch gesendet um zu bemerken wann ein Client vom System getrennt wurde.
Default passwort ist ___ilias2017___.

[SIGN_IN%Para1]

Sender: App
Empfänger Arduino
Parameter1: Passwort (default: ilias2017)
Zykluszeit: < 5s oder Logout

[SIGN_IN%ilias2017]
***
Mit dieser Nachricht quitiert das Arduinosystem erfogreiche Anmeldung eines Apps im System.
Bei einem nicht Erkennbaren String wird ein Fehler zurückgeschickt.
`"[SIGN_IN_RS%Para1%Para2%Para3]\n"`

Sender: Arduino
Empfänger App
Parameter1: Offene Bestellungen im System
Parameter2: Restzeit [s] um offene Bestellungen abzuarbeiten.
Parameter3: Status [SUCCSESSFUL, PW_WRONG, EXT_ORDER]
Zykulszeit: Nach Anmeldung

[SIGN_IN_RS%3%402%SUCCSESSFUL]

## Bestellung
Ein eingeloggter Client setzt über diese Nachricht eine Bestellung an die SmartFactroy ab.

[ORDER%para1%para2]

Sender: App
Empfänger Arduino
Parameter1: Passwort (default: ilias2017)
Parameter1: Bestellstring

[ORDER%ilias2017%para2]









