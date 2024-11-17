# Testrapport iteration 7
> Datum: 28/5        
> Typ av test: Manuell testning       
> Testas i: drifsatt miljö      
> Version: 0.1.6   

## Testrapport


| Test      | UC1 |
| --------- |:----:|
| TC1.1     | OK |
| TC1.2     | OK |
| TC1.3     | OK |
| TC1.4     | OK |
| PASS      | 4/4 |
>Kommentarer: Alla test inom denna testsvit passerar som förväntat.
---
| Test      | UC2 |
| --------- |:----:|
| TC2.1     | OK|
| TC2.2     | OK|
| TC2.3     |  OK |
| TC2.4     | OK |
| TC2.5     | OK |
| TC2.6     | OK |
| PASS      | 6/6 |
>Kommentarer: Tidigare problem med test TC2.4 är löst, nu blir formuläret återställt korrekt vid varje submit.
---
| Test      | UC3 |
| --------- |:----:|
| TC3.1     | OK|
| TC3.2     | OK|
| PASS      | 2/2 |
>Kommentarer:Förra veckans iterations kommentar: "Gällande testning för 'Outfits' behöver göras något ut hur applikationen hanterar raderande av en bild som ingår i en 'outfit'. Bör tas bort helt." testas inte i något av dessa test. Det problemet är dock löst men bör ha ett eget test.
---
| Test      | UC4 |
| --------- |:----:|
| TC4.1     | OK |
| TC4.2     | OK |
| TC4.3     | OK |
| PASS      | 3/3 |
>Kommentarer:Förra veckans problem med att "systemet "glitchar", ibland flimmrar, och visar exempelvis sida för 401 i en kort knappt märkbar stund fastän sidan visst nås och sedan visas, och ska visas." är åtgärdat då min kod var skriven så att onödigt många komponenter och hooks skickade vidare och tog hand om värdet på om en användare var inloggad eller inte. Nu glitchar det bara om man laddar om sidan, gör en refresh, då man faktiskt loggas ut och sedan behöver loggas in igen.
---

| Test      | UC5 |
| --------- |:----:|
| TC5.1     | - |
| TC5.2     | OK |
| TC5.3     | OK |
| TC5.4     | OK |
| TC5.5     | OK |
| PASS      | 4/5 |
>Kommentarer: Har ännu att göra en startsida.
---
| Test      | UC6 |
| --------- |:----:|
| TC6.1     | OK |
| TC6.2     | OK |
| PASS      | 2/2 |
>Kommentarer:
---
| Test      | UC7 |
| --------- |:----:|
| TC7.1     |  -|
| TC7.2     |  -|
| TC7.3     |  -|
| TC7.4     | - |
| TC7.5     | OK |
| TC7.6     | OK * |
| PASS      | 1/6 |
>Kommentarer: * Gällande test TC7.6 så finns funktionalitet nu för att spara JWT i local storage. Detta blev efter försök att skicka med cookie från serversidan vid anrop från klienten, men har ett olöst problem med varför det inte fungerar.