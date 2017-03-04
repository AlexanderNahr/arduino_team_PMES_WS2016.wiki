# Protokollnachrichten

## Anmeldung
### App -> Arduino
Mit dieser Nachricht identifiziert das Arduino eine verbundene App. 
Die Nachricht wird zyklisch gesendet um zu bemerken wann ein Client vom System getrennt wurde.

[SIGN_IN%Para1]

Zykluszeit: < 10s oder Logout
Parameter1: Passwort (default: ilias2017)

### Arduino -> App
Mit dieser Nachricht quitiert das Arduinosystem erfogreiche Anmeldung eines Apps im System.
Bei einem nicht Erkennbaren String wird ein Fehler zurückgeschickt.

"[SIGN_IN_RS%Para1%Para2%Para3]\n"

Parameter1: Offene Bestellungen im System
Parameter2: Restzeit [s] um offene Bestellungen abzuarbeiten
Parameter3: Status [SUCCSESSFUL, PW_WRONG, EXT_ORDER]

## Bestellung
### App -> Arduino
Ein eingeloggter Client setzt über diese Nachricht eine Bestellung an die SmartFactroy ab.

[ORDER%para1%para2]

Parameter1: Passwort (default: ilias2017)
Parameter1: Bestellstring

### Arduino -> App
Antwort des Arduino auf eine erfolgreiche Bestellnachricht. Wird die Bestellung nicht erkannt, so wird eine Errornachricht an den Client versendet.

[ORDER_RS%Para1%Para2%Para3]

Parameter1: Status [SUCCSESSFUL, PW_WRONG, EXT_ORDER, ORDER_WRONG]
Parameter2: Offene Bestellungen im System
Parameter3: Restzeit [s] um offene Bestellungen abzuarbeiten.

[ORDER_RS%SUCCESSFUL%3%923]
## Abmeldung
### App -> Arduino
Sofortiger Logout eines Clients aus der SmartFactory.
[SIGN_OUT]
### Arduino -> App
**No Response - CLOSE CONNECTION**
## Fabriksuche
### App -> Arduino
### Arduino -> App
**Nicht implementiert**
## Error
### Arduino -> App
Kann ein empfangener String des Clients nicht identifiziert werden, antwortet die SmartFactory mit der Errornachricht.
Sobald ein Client zu viele unidentifizierbare Botschaften sendet, trennt die SmartFactory die Verbindung.

[Para1%Para2%Para3%ERROR]



