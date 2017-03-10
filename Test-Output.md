# Finale tests/exploring receiver limitations

## Summary
Man sieht sehr deutlich, dass die Anzahl der Bestellungen heruntergeht mit steigender Anzahl an Bausteinen.

```
5 Bestellungen mit 6 Bausteinen
4 Bestellungen mit 7 Bausteinen
4 Bestellungen mit 8 Bausteinen
3 Bestellungen mit 9 Bausteinen
2 Bestellungen mit 10 Bausteinen
1 Bestellung mit 12 Bausteinen
1 Bestellung mit 20 Bausteinen
```

**Memory usage according to compiler in ALL cases:**
Sketch uses 12,834 bytes (39%) of program storage space. Maximum is 32,256 bytes.
Global variables use 991 bytes (48%) of dynamic memory, leaving 1,057 bytes for local variables. Maximum is 2,048 bytes.

##The following test patters were executed:

**Test Cases I: 6x 6 Bausteine**

5 Bestellungen mit 6 Bausteinen werden korrekt angenommen.

```
Connect: <- b'*HELLO*'
TC0: -> [SIGN_IN%a], <- b'[SIGN_IN_RS%0%0%PW_WRONG]\n', length: 26
TC1: -> [ORDER%ilias2017%6;1;00244;10342;61130;30534;51221;21413], <- b'[ORDER_RS%SUCCESSFUL%0%0]\n', length: 26
TC2: -> [SIGN_IN%ilias2017], <- b'[SIGN_IN_RS%1%175%SUCCESSFUL]\n', length: 30
TC3: -> [SIGN_IN%ilias2017], <- b'[SIGN_IN_RS%1%170%SUCCESSFUL]\n', length: 30
TC4: -> [ORDER%ilias2017%6;1;00244;10342;61130;30534;51221;21413], <- b'[ORDER_RS%SUCCESSFUL%1%165]\n', length: 28
TC5: -> [ORDER%a%1;2;11111;22222;33333], <- b'[ORDER_RS%PW_WRONG%2%340]\n', length: 26
TC6: -> [ORDER%ilias2017%6;1;00244;10342;61130;30534;51221;21413], <- b'[ORDER_RS%SUCCESSFUL%2%335]\n', length: 28
TC7: -> [ORDER%ilias2017%6;1;00244;10342;61130;30534;51221;21413], <- b'[ORDER_RS%SUCCESSFUL%3%510]\n', length: 28
TC8: -> [ORDER%ilias2017%6;1;00244;10342;61130;30534;51221;21413], <- b'[ORDER_RS%SUCCESSFUL%4%685]\n', length: 28
TC9: -> [ORDER%ilias2017%6;1;00244;10342;61130;30534;51221;21413], <- b'[ORDER_RS%ERROR%5%860]\n', length: 23
TC10: -> [SIGN_OUT], <- no data received, length: 16
Connection closed!
```

**Test Cases II: 6x 7 Bausteine**

4 Bestellungen mit 7 Bausteinen werden korrekt angenommen. TC1 ist korrekt zurueckgegben, da '7' Bausteine uebergeben werden, aber nur '6' in als Anzahl dort steht. Mein copy past fehler im skript.
TC9 gibt den 5. Baustein falsch zurueck.

```
Connect: <- b'*HELLO*'
TC0: -> [SIGN_IN%a], <- b'[SIGN_IN_RS%0%0%PW_WRONG]\n', length: 26
TC1: -> [ORDER%ilias2017%6;1;00244;10342;61130;30534;51221;21413;21413], <- b'[ORDER_RS%ORDER_WRONG%0%0]\n', length: 27
TC2: -> [SIGN_IN%ilias2017], <- b'[SIGN_IN_RS%0%0%SUCCESSFUL]\n', length: 28
TC3: -> [SIGN_IN%ilias2017], <- b'[SIGN_IN_RS%0%0%SUCCESSFUL]\n', length: 28
TC4: -> [ORDER%ilias2017%7;1;00244;10342;61130;30534;51221;21413;21413], <- b'[ORDER_RS%SUCCESSFUL%0%0]\n', length: 26
TC5: -> [ORDER%a%1;2;11111;22222;33333], <- b'[ORDER_RS%PW_WRONG%1%175]\n', length: 26
TC6: -> [ORDER%ilias2017%7;1;00244;10342;61130;30534;51221;21413;21413], <- b'[ORDER_RS%SUCCESSFUL%1%170]\n', length: 28
TC7: -> [ORDER%ilias2017%7;1;00244;10342;61130;30534;51221;21413;21413], <- b'[ORDER_RS%SUCCESSFUL%2%345]\n', length: 28
TC8: -> [ORDER%ilias2017%7;1;00244;10342;61130;30534;51221;21413;21413], <- b'[ORDER_RS%SUCCESSFUL%3%520]\n', length: 28
TC9: -> [ORDER%ilias2017%7;1;00244;10342;61130;30534;51221;21413;21413], <- b']\n', length: 2
TC10: -> [SIGN_OUT], <- no data received, length: 16
Connection closed!
```

**Test Cases III: 6x 8 Bausteine**

4 Bestellungen mit 8 Bausteinen mit  weren korrekt erkannt.

```
Connect: <- b'*HELLO*'
TC0: -> [SIGN_IN%a], <- b'[SIGN_IN_RS%0%0%PW_WRONG]\n', length: 26
TC1: -> [ORDER%ilias2017%8;1;00244;10342;61130;30534;51221;21413;21413;21413], <- b'[ORDER_RS%SUCCESSFUL%0%0]\n', length: 26
TC2: -> [SIGN_IN%ilias2017], <- b'[SIGN_IN_RS%1%176%SUCCESSFUL]\n', length: 30
TC3: -> [SIGN_IN%ilias2017], <- b'[SIGN_IN_RS%1%171%SUCCESSFUL]\n', length: 30
TC4: -> [ORDER%ilias2017%8;1;00244;10342;61130;30534;51221;21413;21413;21413], <- b'[ORDER_RS%SUCCESSFUL%1%166]\n', length: 28
TC5: -> [ORDER%a%1;2;11111;22222;33333], <- b'[ORDER_RS%PW_WRONG%2%341]\n', length: 26
TC6: -> [ORDER%ilias2017%8;1;00244;10342;61130;30534;51221;21413;21413;21413], <- b'[ORDER_RS%SUCCESSFUL%2%336]\n', length: 28
TC7: -> [ORDER%ilias2017%8;1;00244;10342;61130;30534;51221;21413;21413;21413], <- b'[ORDER_RS%SUCCESSFUL%3%511]\n', length: 28
TC8: -> [ORDER%ilias2017%8;1;00244;10342;61130;30534;51221;21413;21413;21413], <- b'[ORDER_RS%ORDER_WRONG%4%686]\n', length: 29
TC9: -> [ORDER%ilias2017%8;1;00244;10342;61130;30534;51221;21413;21413;21413], <- b'[4%681]\n', length: 8
TC10: -> [SIGN_OUT], <- no data received, length: 16
Connection closed!
```

**Test Cases IV: 6x 9 Bausteine**

3 Bestellungen mit 9 Bausteinen werden korrekt erkannt.

```
Connect: <- b'*HELLO*'
TC0: -> [SIGN_IN%a], <- b'[SIGN_IN_RS%0%0%PW_WRONG]\n', length: 26
TC1: -> [ORDER%ilias2017%9;1;00244;10342;61130;30534;51221;21413;21413;21413;21413], <- b'[ORDER_RS%SUCCESSFUL%0%0]\n', length: 26
TC2: -> [SIGN_IN%ilias2017], <- b'[SIGN_IN_RS%1%176%SUCCESSFUL]\n', length: 30
TC3: -> [SIGN_IN%ilias2017], <- b'[SIGN_IN_RS%1%171%SUCCESSFUL]\n', length: 30
TC4: -> [ORDER%ilias2017%9;1;00244;10342;61130;30534;51221;21413;21413;21413;21413], <- b'[ORDER_RS%SUCCESSFUL%1%166]\n', length: 28
TC5: -> [ORDER%a%1;2;11111;22222;33333], <- b'[ORDER_RS%PW_WRONG%2%341]\n', length: 26
TC6: -> [ORDER%ilias2017%9;1;00244;10342;61130;30534;51221;21413;21413;21413;21413], <- b'[ORDER_RS%SUCCESSFUL%2%336]\n', length: 28
TC7: -> [ORDER%ilias2017%9;1;00244;10342;61130;30534;51221;21413;21413;21413;21413], <- b'[ORDER_RS%ORDER_WRONG%3%511]\n', length: 29
TC8: -> [ORDER%ilias2017%9;1;00244;10342;61130;30534;51221;21413;21413;21413;21413], <- b'[3%506]\n', length: 8
TC9: -> [ORDER%ilias2017%9;1;00244;10342;61130;30534;51221;21413;21413;21413;21413], <- b'[ORDER_RS%ORDER_WRONG%4%681]\n', length: 29
TC10: -> [SIGN_OUT], <- no data received, length: 16
Connection closed!
```

**Test Cases V: 6x 10 Bausteine**

2 Bestellungen mit 10 Bausteinen werden korrekt erkannt.

```
Connect: <- b'*HELLO*'
TC0: -> [SIGN_IN%a], <- b'[SIGN_IN_RS%0%0%PW_WRONG]\n', length: 26
TC1: -> [ORDER%ilias2017%10;1;00244;10342;61130;30534;51221;21413;21413;21413;21413;21413], <- b'[ORDER_RS%SUCCESSFUL%0%0]\n', length: 26
TC2: -> [SIGN_IN%ilias2017], <- b'[SIGN_IN_RS%1%176%SUCCESSFUL]\n', length: 30
TC3: -> [SIGN_IN%ilias2017], <- b'[SIGN_IN_RS%1%171%SUCCESSFUL]\n', length: 30
TC4: -> [ORDER%ilias2017%10;1;00244;10342;61130;30534;51221;21413;21413;21413;21413;21413], <- b'[ORDER_RS%SUCCESSFUL%1%166]\n', length: 28
TC5: -> [ORDER%a%1;2;11111;22222;33333], <- b'[ORDER_RS%PW_WRONG%2%341]\n', length: 26
TC6: -> [ORDER%ilias2017%10;1;00244;10342;61130;30534;51221;21413;21413;21413;21413;21413], <- b'[ORDER_RS%ORDER_WRONG%2%336]\n', length: 29
TC7: -> [ORDER%ilias2017%10;1;00244;10342;61130;30534;51221;21413;21413;21413;21413;21413], <- b']\n', length: 2
TC8: -> [ORDER%ilias2017%10;1;00244;10342;61130;30534;51221;21413;21413;21413;21413;21413], <- b'[ORDER_RS%ORDER_WRONG%3%506]\n', length: 29
TC9: -> [ORDER%ilias2017%10;1;00244;10342;61130;30534;51221;21413;21413;21413;21413;21413], <- b'[SIGN_IN_RS%3%501%ERROR]\n', length: 25
TC10: -> [SIGN_OUT], <- no data received, length: 16
Connection closed!
```

**Test Cases VI: 6x 11 Bausteine**

2 Bestellungen mit 11 Bausteinen werden korrekt erkannt.
Nach TC5 wird _ORDER_WRONG_ zurueck gegeben. Anschliessend werden 2 Bestellungen korrekt erkannt.

```
Connect: <- b'*HELLO*'
TC0: -> [SIGN_IN%a], <- b'[SIGN_IN_RS%0%0%PW_WRONG]\n', length: 26
TC1: -> [ORDER%ilias2017%11;1;00244;10342;61130;30534;51221;21413;21413;21413;21413;21413;21413], <- b'[ORDER_RS%SUCCESSFUL%0%0]\n', length: 26
TC2: -> [SIGN_IN%ilias2017], <- b'[SIGN_IN_RS%1%175%SUCCESSFUL]\n', length: 30
TC3: -> [SIGN_IN%ilias2017], <- b'[SIGN_IN_RS%1%170%SUCCESSFUL]\n', length: 30
TC4: -> [ORDER%ilias2017%11;1;00244;10342;61130;30534;51221;21413;21413;21413;21413;21413;21413], <- b'[ORDER_RS%SUCCESSFUL%1%165]\n', length: 28
TC5: -> [ORDER%a%1;2;11111;22222;33333], <- b'[ORDER_RS%PW_WRONG%2%340]\n', length: 26
TC6: -> [ORDER%ilias2017%11;1;00244;10342;61130;30534;51221;21413;21413;21413;21413;21413;21413], <- b'[ORDER_RS%ORDER_WRONG%2%335]\n', length: 29
TC7: -> [ORDER%ilias2017%11;1;00244;10342;61130;30534;51221;21413;21413;21413;21413;21413;21413], <- b'[ORDER_RS%SUCCESSFUL%2%330]\n', length: 28
TC8: -> [ORDER%ilias2017%11;1;00244;10342;61130;30534;51221;21413;21413;21413;21413;21413;21413], <- b'[ORDER_RS%SUCCESSFUL%3%505]\n', length: 28
TC9: -> [ORDER%ilias2017%11;1;00244;10342;61130;30534;51221;21413;21413;21413;21413;21413;21413], <- b'[SIGN_IN_RS%4%680%ERROR]\n', length: 25
TC10: -> [SIGN_OUT], <- no data received, length: 16
Connection closed!
```

**Test Cases VII: 6x 12 Bausteine**

1 Bestellung mit 12 Bausteinen wird korrekt erkannt. Ab TC7 flip-flop.

```
Connect: <- b'*HELLO*'
TC0: -> [SIGN_IN%a], <- b'[SIGN_IN_RS%0%0%PW_WRONG]\n', length: 26
TC1: -> [ORDER%ilias2017%12;1;00244;10342;61130;30534;51221;21413;21413;21413;21413;21413;21413;21413], <- b'[ORDER_RS%SUCCESSFUL%0%0]\n', length: 26
TC2: -> [SIGN_IN%ilias2017], <- b'[SIGN_IN_RS%1%175%SUCCESSFUL]\n', length: 30
TC3: -> [SIGN_IN%ilias2017], <- b'[SIGN_IN_RS%1%170%SUCCESSFUL]\n', length: 30
TC4: -> [ORDER%ilias2017%12;1;00244;10342;61130;30534;51221;21413;21413;21413;21413;21413;21413;21413], <- b']\n', length: 2
TC5: -> [ORDER%a%1;2;11111;22222;33333], <- b'[ORDER_RS%PW_WRONG%2%340]\n', length: 26
TC6: -> [ORDER%ilias2017%12;1;00244;10342;61130;30534;51221;21413;21413;21413;21413;21413;21413;21413], <- b'[ORDER_RS%ORDER_WRONG%2%335]\n', length: 29
TC7: -> [ORDER%ilias2017%12;1;00244;10342;61130;30534;51221;21413;21413;21413;21413;21413;21413;21413], <- b'[ORDER_RS%SUCCESSFUL%2%330]\n', length: 28
TC8: -> [ORDER%ilias2017%12;1;00244;10342;61130;30534;51221;21413;21413;21413;21413;21413;21413;21413], <- b'[ORDER_RS%SUCCESSFUL%3%505]\n', length: 28
TC9: -> [ORDER%ilias2017%12;1;00244;10342;61130;30534;51221;21413;21413;21413;21413;21413;21413;21413], <- b'[ORDER_RS%SUCCESSFUL%4%680]\n', length: 28
TC10: -> [SIGN_OUT], <- no data received, length: 16
Connection closed!
```

**Test Cases VIII: 6x 20 Bausteine**

1 Bestellung mit 20 Bausteinen wird korrekt erkannt. Ab TC5 flip-flopped es dann wie in 'Test Cases VI'

```
Connect: <- b'*HELLO*'
TC0: -> [SIGN_IN%a], <- b'[SIGN_IN_RS%0%0%PW_WRONG]\n', length: 26
TC1: -> [ORDER%ilias2017%20;1;00244;00244;00244;00244;00244;00244;00244;00244;00244;00244;00244;00244;00244;00244;00244;00244;00244;00244;00244;00244], <- b'[ORDER_RS%SUCCESSFUL%0%0]\n', length: 26
TC2: -> [SIGN_IN%ilias2017], <- b'[SIGN_IN_RS%1%176%SUCCESSFUL]\n', length: 30
TC3: -> [SIGN_IN%ilias2017], <- b'[SIGN_IN_RS%1%171%SUCCESSFUL]\n', length: 30
TC4: -> [ORDER%ilias2017%20;1;00244;00244;00244;00244;00244;00244;00244;00244;00244;00244;00244;00244;00244;00244;00244;00244;00244;00244;00244;00244], <- b']\n', length: 2
TC5: -> [ORDER%a%1;2;11111;22222;33333], <- b'[ORDER_RS%PW_WRONG%2%341]\n', length: 26
TC6: -> [ORDER%ilias2017%20;1;00244;00244;00244;00244;00244;00244;00244;00244;00244;00244;00244;00244;00244;00244;00244;00244;00244;00244;00244;00244], <- b'[ORDER_RS%SUCCESSFUL%2%336]\n', length: 28
TC7: -> [ORDER%ilias2017%20;1;00244;00244;00244;00244;00244;00244;00244;00244;00244;00244;00244;00244;00244;00244;00244;00244;00244;00244;00244;00244], <- b']\n', length: 2
TC8: -> [ORDER%ilias2017%20;1;00244;00244;00244;00244;00244;00244;00244;00244;00244;00244;00244;00244;00244;00244;00244;00244;00244;00244;00244;00244], <- b'[ORDER_RS%SUCCESSFUL%4%686]\n', length: 28
TC9: -> [ORDER%ilias2017%20;1;00244;00244;00244;00244;00244;00244;00244;00244;00244;00244;00244;00244;00244;00244;00244;00244;00244;00244;00244;00244], <- b'[ORDER_RS%ERROR%5%861]\n', length: 23
TC10: -> [SIGN_OUT], <- no data received, length: 16
Connection closed!
```