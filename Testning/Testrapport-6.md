# Testrapport iteration 6
> Datum: 17/5 och 22/5         
> Typ av test: Manuell testning       
> Testas i: utvecklingsmiljö (Tester UC6 i drifsatt miljö)            
> Version: 0.1.5   
  

## Testrapport


| Test      | UC1 |
| --------- |:----:|
| TC1.1     | OK |
| TC1.2     | OK |
| TC1.3     | OK |
| TC1.4     | OK |
| PASS      | 4/4 |
>Kommentarer: Testsviten UC1 är nu testbar då funktionalitet för inloggning, anrop mot server med JWT, är implementerad.
---
| Test      | UC2 |
| --------- |:----:|
| TC2.1     | OK|
| TC2.2     | OK|
| TC2.3     |  OK |
| TC2.4     | - |
| TC2.5     | OK |
| TC2.6     | OK |
| PASS      | 5/6 |
>Kommentarer: Det finns ett problem vid test TC2.4 som är uppdaterad från och med denna iteration för att testa kravet bättre. Det finns ett problem vid uppladdning av flera bilder på rad, då radioknapparna inte helt fungerar vid andra omgången vidval av samma kategori som tidigare.
---
| Test      | UC3 |
| --------- |:----:|
| TC3.1     | OK|
| TC3.2     | OK|
| PASS      | 2/2 |
>Kommentarer:Fungerar som planerat. Gällande testning för 'Outfits' behöver göras något ut hur applikationen hanterar raderande av en bild som ingår i en 'outfit'. Bör tas bort helt.
---
| Test      | UC4 |
| --------- |:----:|
| TC4.1     | OK |
| TC4.2     | OK |
| TC4.3     | OK |
| PASS      | 3/3 |
>Kommentarer:Testen inom testsviten UC4 passerar då applikationen nu anpassar sig beroende på om användaren är inloggad eller inte. Ett stort problem är dock hur systemet uppdateras gällande detta, då jag ser att den "glitchar", ibland flimmrar, och visar exempelvis sida för 404 i en kort kort knappt märkbar stund fastän sidan visst nås och sedan visas, och ska visas.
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
>Kommentarer:backend är driftsatt på cscloud / nginx och frontend är nu driftsatt på netlify.