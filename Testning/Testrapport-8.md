# Testrapport iteration 8
> Datum: 1/6                      
> Typ av test: Manuell testning, automatiskt enhetstest           
> Testas i: drifsatt miljö, , automatiskt enhetstest i utvecklingsmiljö             
> Version: 1.0.0   

## Testrapport


| Test      | UC1 |
| --------- |:----:|
| TC1.1     | OK |
| TC1.2     | OK |
| TC1.3     | OK |
| TC1.4     | OK |
| PASS      | 4/4 |
>Kommentarer: Passerar som förväntat som enligt tidigare iterationer, fungerar även likadant i driftsatt miljö.
---
| Test      | UC2 |
| --------- |:----:|
| TC2.1     | OK |
| TC2.2     | OK|
| TC2.3     | OK  |
| TC2.4     | OK |
| TC2.5     | OK |
| TC2.6     |  OK|
| PASS      | 6/6 |
>Kommentarer: Passerar som förväntat som enligt tidigare iterationer, fungerar även likadant i driftsatt miljö
---
| Test      | UC3 |
| --------- |:----:|
| TC3.1     | OK |
| TC3.2     | OK |
| TC3.3     | OK |
| PASS      |  3/3 |
>Kommentarer:Passerar som förväntat som enligt tidigare iterationer, fungerar även likadant i driftsatt miljö. Test TC3.3 är nyligen tillagt för att testa att användaren kan se alla sparade outfits.
---
| Test      | UC4 |
| --------- |:----:|
| TC4.1     | OK |
| TC4.2     | OK |
| TC4.3     | OK |
| PASS      |  3/3|
>Kommentarer: Dessa tester som testar autentiseringen passerar som tidigare iterationer.
---

| Test      | UC5 |
| --------- |:----:|
| TC5.1     | OK  |
| TC5.2     | OK  |
| TC5.3     | OK  |
| TC5.4     | OK  |
| TC5.5     | OK  |
| TC5.6     | OK  |
| PASS      | 6/6 |
>Kommentarer: Testerna under testsvit 5 passerar som förväntat och applikationen har nu en startsida, ett test som har misslyckats vid tidigare iterationer. Test TC5.6 är nytillkommet och testar kravet om applikationen har en spelliknande design, vilket bryts ner i mina issues till att innebära att applikationen har en tydlig UI med stora färgglada knappar, vilket får vara definitionen för kravet att det är spelliknande.
---
| Test      | UC6 |
| --------- |:----:|
| TC6.1     | OK |
| TC6.2     | OK |
| PASS      |  2/2|
>Kommentarer: Applikationen är fortsatt driftsatt och fungerande och testerna under denna iteration görs i driftsatt miljö, utöver det automatiska enhetstester som görs i utvecklingsmiljö.
---
| Test      | UC7 |
| --------- |:----:|
| TC7.1     |  OK|
| TC7.2     |  OK|
| TC7.3     |  OK|
| TC7.4     | OK |
| TC7.5     | OK |
| TC7.6     |  OK |
| TC7.7     | OK |
| PASS      | 7/7 |
>Kommentarer: Testen inom sviten UC7 passerar utan problem då buggar från förra iterationen då hann åtgärdas. Testerna inom denna svit testar delvis krav som testas med andra tester, men här mer ingående - exempelvis testar andra tester redan att flashmeddelanden visar - men här testar vi att flashmeddelanden kan visas flera gånger på rad. Jag hade även en bugg där min applikation vid rendering läser in om användaren är inloggad eller inte - detta var inbäddat i två för många hooks och det skapade en omväg för min kod och en fördröjning av rendering av korrekt sida för en inloggad användare som gärna inte vill se en 401 när den inte bör. 
---
| Test      | UC8 |
| --------- |:----:|
| TC8.1     |  OK|
| TC8.2     |  OK|
| TC8.3     |  OK|
| TC8.4     | OK |
| TC8.5     | OK |
| TC8.6     |  OK |
| TC8.7     | 0 |
| TC8.8     | 0 |
| TC8.9     | OK |
| PASS      | 7/9 |
>Kommentarer: Dessa tester skapades under denna iteration, som anges under testsvitens testspecifikation är detta kompletterande tester som inte har hunnits regressionstestas då dessa tester testar de krav som jag nu under utvärdering inser behöver komplettering. Test 8.8 och 6.7 går inte igenom, dessa testar krav som inom projektet är issues med label 'optional' (#15, #21) och kraven är inte implementerade. Här testas att jwt sparas som kakor, även om vi sett att användaren kunnat hålla sig inloggad tidigare (då via local storage) så testar vi nu att det sker på ett specifikt sätt. Applikationen är en PWA då den är installerbar och har en manifest.json fil som är uppdaterad med logo och namn.

## Automatiskt enhetstest
| Test      | UC9 |
| --------- |:----:|
| TC9.1     | OK |
| TC9.2     | OK |
| TC9.3     | OK |
| PASS      | 3/3 |
>Kommentarer: Har nu implementerat automatiskt enhetstest med React testing library. Metoden som testas innehåller if satser och finns i klientsidans källkod (https://gitlab.lnu.se/1dv613/student/be222gr/projects/dressup) och under src -> components -> LookPart.js