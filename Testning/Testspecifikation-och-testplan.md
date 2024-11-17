## Målbeskrivning

Målet med detta dokument är att skapa överblick över testningen i projektet och sedan dokumentera de enskilda manuella testerna.

## Vad kommer testas och hur?
- Testmiljö: Chrome 113, Node 19.2.0, NPM 8.19.3, React 18.2.0
- Testas i utvecklingmiljö: serversidans kod på localhost:5000, klientsidans kod på localhost:3000            
- Testas i driftsatt miljö: serversidans kod (https://cscloud7-134.lnu.se/dressup/api/v1), klientsidans kod (https://i-am-dressup.netlify.app/)        
- Automatiskt enhetstest: testing-library/react ^13.4.0 (Metoden som testas innehåller if satser och finns i dressup klientside kod (https://gitlab.lnu.se/1dv613/student/be222gr/projects/dressup) och testar komponenten 'LookPart.js')
- Version kommer ändras per iteration, och visa på olika stadier av applikationen som är under ständig utveckling. Vid sista iterationen kommer slutversionen av applikationen att testas och därför anges v1.0.0.

# Manuell testning:

## UC1 - Användarkonto

### TC1.1 - Skapa konto
> Scenario: Skapa ett konto
> Förutsättning: Användarnamnet ska inte redan vara i bruk. Befinn dig på applikationens 'Account' sida.
#### Teststeg / indata
* Klicka på knapp "register"
* Fyll i mailadress "hejhopp@hotmail.com"
* Fyll i förnamn "Beata"
* Fyll i efternamn "Eriksson"
* Fyll i användarnamn "beata"
* Fyll i lösenord "thePassword" och tryck på enter
#### Förväntad utdata
* Systemet visar texten: "You are now registered!"  
* Knapp för att kunna logga in synlig
#### Testat: 
| Datum för testning |Test OK |
| ------ | ------ | 
|   17/5    |   -     |
|     20/5  |     OK   |
|     28/5  |     OK   |
|     1/6  |     OK   |
---
### TC1.2 - Lösenord för kort
> Scenario: En användare försöker skapa ett konto med ett lösenord som är kortare än 10 tecken
> Förutsättning: Ingen användare med detta användarnamn ska redan finnas registrerad
. Befinn dig på applikationens 'Account' sida.
#### Teststeg / indata
* Klicka på knappen 'register'
* Fyll i mailadress "hej@hotmail.com"
* Fyll i förnamn "Beata"
* Fyll i efternamn "Eriksson"
* Fyll i användarnamn "beata"
* Fyll i lösenord "thePass" och tryck på enter
#### Förväntad utdata
* Inget konto skapat, användare får felmeddelande att lösenordet är för kort.
#### Testat: 
| När testad |  Test OK  | 
| ------ | ------ | 
|     17/5  |     OK   |
|     20/5   |     OK   |
|     28/5  |     OK   |
|     1/6  |     OK   |
---
### TC1.3 - Logga in till ett befintligt konto
> Scenario: En användare försöker logga in till ett redan existerande konto
> Förutsättning: Kontot beata med lösenordet thePassword ska vara registrerat. Befinn dig på applikationens 'Account' sida.
#### Teststeg / Indata
* Klicka på knapp 'Log in'
* Skriv in användarnamnetnamnet "beata"
* Skriv in lösenordet "thePassword"
#### Förväntad utdata
* Flashmeddelande som säger "You are now logged in"  
* Applikationen visar "welcome beata"
* Logga in knapp / sida in längre tillgänglig - ersatt med en logga ut / radera konto sida
#### Testat: 
| När testat | Test OK| 
| ------ | ------ |
|    17/5    |    -    |
|    20/5    |   OK     |
|     28/5  |     OK   |
|     1/6  |     OK   |
---
### TC1.4 - Radera ett befintligt konto.
> Scenario: En användare försöker radera en redan registrerad användare, ett befintligt konto
> Förutsättning: Kontot beata med lösenord thePassword ska vara registrerat och inloggat.
#### Teststeg / indata
* Klicka på 'Account'  i applikationens huvudmeny
* Systemet visar 'delete account' knapp
* Klicka på 'delete account'
#### Förväntad utdata
* Flashmeddelande visar "Your account was deleted"  
* Logga ut sida är inte längre tillgänglig, i stället visas knapp för att logga in eller registrera sig
#### Testat: 
| När testat | Test OK | 
| ------ | ------ |
|  17/5  | -  |
|    20/5    |    OK    |
|     28/5  |     OK   |
|     1/6  |     OK   |
---
## UC2 - Bilder

### TC2.1 -Ladda upp bilder till applikation    
> Scenario: En användare försöker ladda upp en bild till applikationen
> Förutsättning: Användaren ska inte vara inloggad och applikationen ska ännu inte kräva det. (UPD: 17/5 kräver att användaren är inloggad)
#### Teststeg / indata
* Klicka på 'upload' knappen från applikationens huvudmeny
* Systemet visar en knapp för att välja fil
* Välj en bildfil (får inte vara större än 70kb)
* Välj vilken kategori bilden ska sparas i
* Klicka på enter / submit.
* Gå till 'closet' från huvudmenyn
#### Förväntad utdata
* ~~Den valda bilden visas för användaren~~ (UPD. borttaget 20/5)
* Flashmeddelande: "The image was uploaded"
* Under closet ser du bilden du precis la upp
#### Testat: 
| När testat | Test OK | 
| ------ | ------ |
|  24/4  |  - |
|  2/5   |  OK  | 
|  8/5   |  OK  |
|  20/5   |  OK  |
|     28/5  |     OK   |
|     1/6  |     OK   |
---
### TC2.2 - Visar kläder per kategori
> Scenario: Användaren kan klicka på respektive befintlig kategori för att visa kläderna för enbart den kategorin
> Förutsättning: Meny för alla kategorier ska finnas i undermeny när användaren klickar på "My closet". Minst en bild ska finnas inom varje kategori. (UPD: 17/5 kräver att användaren är inloggad)
#### Teststeg / indata
* Klicka på 'My closet' knappen i huvudmenyn
* Systemet visar de olika kategorierna som finns
* Klicka på knappen för kateogorin 'pants'
* Klicka på knappen för kateogorin 'tops'
#### Förväntad utdata
* Alla byxor (pants) (minst en) som finns i kategorin ska visas
* Alla byxor (tops) (minst en) som finns i kategorin ska visas
* Inga andra plagg tillhörande annan kategori ska visas
#### Testat: 
| När testat | Test OK |
| ------ | ------ |
|    2/5  | OK     | 
|      8/5  |  OK      |
|      20/5  |  OK      |
|     28/5  |     OK   |
|     1/6  |     OK   |
---
### TC2.3 - Radera en bild av ett plagg.
> Scenario: användaren vill radera ett specifikt plagg från applikationen 
> Förutsättning: Åtminstonde ett plagg finns uppladdad till applikationen (UPD: 17/5 kräver att användaren är inloggad)
#### Teststeg  / indata
* Klicka på 'My closet'-knappen i applikationens huvudmeny    
* Klicka på den första bilden
* Klicka på 'delete'-knappen intill bilden       
#### Förväntad utdata    
* Användaren är kvar på sidan men plagget försvinner   
* Plagget ska inte längre visas för användaren     
* Plagget ska inte längre finnas i applikationens databas     
#### Testat: 
| När testat | Test OK  |
| ------ | ------ |
|    15/5    |    OK    | 
|    20/5    |    OK    |
|     28/5  |     OK   |
|     1/6  |     OK   |

---
### TC2.4 - Användaren laddar upp flera bilder på rad
> Scenario: Användaren har precis laddat upp en bild och vill ladda upp en till bild i samma kategori
> Förutsättning: Användaren har precis laddat upp en bild (klickat på submit) till kategorin shoes. ~~och den precis uppladdade bilden visas för användaren~~ och användaren är fortfarande kvar på Upload sidan. (UPD: 17/5 kräver att användaren är inloggad)
#### Teststeg / indata
* Välj en ny bildfil
* Välj kategori 'shoes'
* Klicka på enter / submit.
#### Förväntad utdata
* ~~Den valda bilden visas för användaren~~
* ~~Du kan (måste) välja kategori till bilden~~
* ~~Ingen annan bild utöver den som precis laddats upp visas för användaren~~
* Flashmeddelande: 'The image was uploaded'
* Formuläret för uppladdning resetas
#### Testat: 
| När testat | Test OK  | 
| ------ | ------ |
|    3/5 | OK     |
|   12/5 |   OK |
|   20/5 |   - (uppdaterat)  |
|     28/5  |     OK   |
|     1/6  |     OK   |
---
### TC2.5 - Användaren måste välja kategori
> Scenario: Användaren försöker ladda upp en bild utan att välja kategori
> Förutsättning: Användaren befinner sig på applikationens 'upload'-sida. (UPD: 17/5 kräver att användaren är inloggad)
#### Teststeg / indata
* Systemet visar en 'välj fil'-knapp
* Användaren väljer en fil från sin dator
* Användaren klickar på submit
#### Förväntad utdata
* När användaren klickar på submit så sparas inte bilden
* Det visas ett meddelenade intill knapparna för val av kategori som säger att det är obligatoriskt att välja en kategori
#### Testat: 
| När testat | Test OK  |
| ------ | ------ |
|    3/5 | OK     | 
|     20/5   |   OK     |
|     28/5  |     OK   |
|     1/6  |     OK   |
---
### TC2.6 - Användaren kan bara använda en kategori
> Scenario: Användaren försöker ladda upp en bild och klickar i val för mer än en kategori
> Förutsättning: Användaren befinner sig på applikationens 'upload'-sida. (UPD: 17/5 kräver att användaren är inloggad)
#### Teststeg / indata
* Systemet visar en 'välj fil'-knapp
* Användaren väljer en fil från sin dator och klickar OK
* Användaren klickar på en knapp för kategorin 'pants'
* Användaren klickar på en knapp för kategorin 'shoes'
#### Förväntad utdata
* När användaren klickar på kategorin 'pants' blir det valet markerat     
* När användaren klickar på kategorin 'shoes' blir "pants" av markerat och 'shoes' blir markerat     
#### Testat: 
| När testat | Test OK | 
| ------ | ------ |
|    3/5 | OK     | 
|    20/5 | OK    |
|     28/5  |     OK   |
|     1/6  |     OK   |
---
## UC3 - Outfits
### TC3.1 - Bläddra mellan kläder för varje kategori i 'Outfit Builder'
> Scenario: En användare kan visa ett plagg för varje kategori och bläddra mellan plaggen som finns i varje kategorin
> Förutsättning: Det finns minst två plagg uppladdat inom varje befintlig kategori. (UPD: 17/5 kräver att användaren är inloggad)
#### Teststeg / indata
* Klicka på 'build'-knappen i applikationens huvudmeny
* Systemet förväntas visa tre (för nuvarande finns tre kategorier) olika rutor med bilder på ett plagg från respektive kategori med pilar intill för att gå bakåt och framåt
* Klicka på bakåt pilen tills du ser det första plagget igen
* Klicka på framåt pilen tills du ser det första plagget igen
* Repetera från steg 3 för respektive kategori
#### Förväntad utdata
* Systemet visar tre (för nuvarande finns tre kategorier) olika rutor med bilder på ett plagg från respektive kategori med pilar intill för att gå bakåt och framåt      
* När du går bakåt itererar du igenom alla plagg för den kategorin baklänges och när du går framåt itererar du igenom alla plagg för den kategorin framlänges      
* När du når det sista eller första plagget börjar itereringen om igen (dvs du når aldrig ett stopp)      
* Alla plagg/bilder som finns sparade inom respektive kategori, och inga andra plagg som tillhör en annan kategori, kommer upp vid bläddring      
#### Testat: 
| När testat | Test OK  |
| ------ | ------ |
|  3/5  |  OK  | 
|  12/5  |  OK  | 
|  20/5  |  OK  | 
|     28/5  |     OK   |
|     1/6  |     OK   |
---
### TC3.2 - Spara en ihopbyggd outfit
> Scenario: En användare har byggt ihop en outfit och vill spara den
> Förutsättning: Det finns minst ett plagg uppladdat inom varje befintlig kategori (UPD 17/5: Användaren är inloggad)
#### Teststeg / indata
* Klicka på 'build'-knappen i applikationens huvudmeny
* Systemet förväntas visa tre (för nuvarande finns tre kategorier) olika rutor med bilder på ett plagg från respektive kategori med pilar intill för att gå bakåt och framåt
* Du klickar på save outfit
* Du går till 'closet' via huvudmenyn
* Du klickar på 'looks'
#### Förväntad utdata
* Outfiten du precis sparade är synlig     
#### Testat: 
| När testat | Test OK  |
| ------ | ------ |
|  14/5  |  OK  |
|  20/5  |  OK  |
|  28/5  |  OK  |
|  1/6  |  OK  |
---
### TC3.3 - Alla ihopbyggda outfits finns sparade
> Scenario: En användare har byggt ihop en andra outfit och vill spara den
> Förutsättning: Det finns minst en outfit sparad och du sparar nu en till.
#### Teststeg / indata
* Du klickar på save outfit
* Du går till 'closet' via huvudmenyn
* Du klickar på 'looks'
#### Förväntad utdata
* Outfiten som redan var sparad är synlig
* Outfiten du precis sparade är synlig     
#### Testat: 
| När testat | Test OK  |
| ------ | ------ |
|  1/6  |  OK  |
---
## UC4 - Autentisering

### TC4.1 - En ej inloggad användare kan inte se några bilder
> Scenario: En användare som inte är inloggad har inte tillgång till sidor som kräver att användaren är inloggad.
> Förutsättning: Det finns funktionalitet för att registrera ett konto och logga in.
#### Teststeg / indata
* Starta applikationen
* Applikationen visar en huvudmeny
#### Förväntad utdata
* Huvudmenyn visar ingen knapp för 'my closet'     
* Huvudmenyn visar ingen knapp för 'outfit builder'  
* Huvudmenyn visar ingen knapp för 'upload'       
#### Testat: 
| När testat |Test OK | 
| ------ | ------ |
|  17/5 |  - |
|  20/5 |  OK |
|     28/5  |     OK   |
|     1/6  |     OK   |
---
### TC4.2 401 visas för en icke-autentiserad användare
> Scenario: En användare som inte är inloggad har inte tillgång till sidor som kräver att användaren är inloggad.
> Förutsättning: Det finns funktionalitet för att registrera ett konto och logga in.
#### Teststeg / indata
* Skriv in applikationens url '.../upload'
#### Förväntad utdata
* Felsida visas 401 Unauthorized      
#### Testat: 
| När testat |Test OK | 
| ------ | ------ |
| 20/5 |  OK |
|     28/5  |     OK   |
|     1/6  |     OK   |
---
### TC4.3 - Account page ändras vid inloggning
> Scenario: En användare loggar in och logga ut page ska bli synlig istället för logga in / register
> Förutsättning: Användaren med uppgifter användarnamn: 'beata' lösenord:'thePassword' finns registrerad.
#### Teststeg / indata
* Klicka på 'account' i huvudmenyn
* Klicka på 'Log in' knappen
* Ange användarnamn: 'bealoppan' 
* Ange lösenord:'bealoppan1'
* Klicka på 'Log in'
#### Förväntad utdata
* Du får ett flashmeddelande att du är inloggad
* Val för log in är inte tillgängligt
* Val för register är inte tillgängligt
* Knapp för log out är synlig
#### Testat: 
| När testat | Test OK |
| ------ | ------ |
|  20/5 |  OK |
|     28/5  |     OK   |
|     1/6  |     OK   |
---
## UC5 - Design / UI

### TC5.1 - Applikationen ska ha en informativ startsida
> Scenario: En användare startar applikationen och vill mötas av en informativ startsida
> Förutsättning: Det finns en huvudmeny och en 'home' knapp
#### Teststeg / indata
* Starta applikationen
* Systemet bör visa en huvudmeny med en 'home'-knapp vilket användaren direkt ska hamna
#### Förväntad utdata
* startsidan (home) ger användaren en beskrivning av applikationen, hur den används och hur man gör.    
#### Testat: 
| När testat | Test OK |
| ------ | ------ |
|  14/5  |  - |
|  20/5  |  - |
|     28/5  |     -   |
|     1/6  |   OK   |
---
### TC5.2 - Applikationen ska ha en ständigt synlig huvudmeny
> Scenario: En användare befinner sig på applikationen och ser alltid huvudmenyn
> Förutsättning: Det finns en huvudmeny med knappar som vid klick renderar olika pages. Användaren är inloggad. 
#### Teststeg / indata
* Starta applikationen
* Systemet bör visa en huvudmeny
* Klicka på respektive knapp
#### Förväntad utdata
* Vart du än klickar så är huvudmenyn synlig    
#### Testat: 
| När testat | Test OK |
| ------ | ------ |
|  14/5  |  OK |
|  20/5  |  OK |
|     28/5  |     OK   |
|     1/6  |     OK   |
---
### TC5.3 - Flashmeddelande vid uppladdning av för stor bild
> Scenario: Användaren laddar upp en bild som är för stor
> Förutsättning: Användaren är inloggad
#### Teststeg / indata
* Klicka på 'Upload' i huvudmenyn
* Välj en bildfil över 100kb
#### Förväntad utdata
* Du får ett flashmeddelande att bildfilen är för stor och formuläret resettas och du kan börja om.
#### Testat: 
| När testat | Test OK |
| ------ | ------ |
| 20/5  | OK  |
|     28/5  |     OK   |
|     1/6  |     OK   |
---
### TC5.4 - Flashmeddelande vid användare registrerad
> Scenario: En icke-inloggad användare registrerar sig
> Förutsättning: Användaren är inte inloggad men har fyllt i formulär för registrering med giltiga värden.
#### Teststeg / indata
* Se till så att fälten är ifyllda korrekt
* Klicka på 'Register'
#### Förväntad utdata
* Du får ett flashmeddelande att du är registrerad och kan logga in
* Du befinner dig fortfarande på 'Account' sidan med 'log in' knapp synlig
#### Testat: 
| När testat | Test OK |
| ------ | ------ |
|  22/5 |  OK |
|     28/5  |     OK   |
|     1/6  |     OK   |
---
### TC5.5 - Flashmeddelande när användare loggar in
> Scenario: En användare loggar in och vill bli notifierad
> Förutsättning: Användaren med uppgifter användarnamn: 'bealoppan' lösenord:'bealoppan1' finns registrerad.
#### Teststeg / indata
* Klicka på 'account' i huvudmenyn
* Klicka på 'Log in' knappen
* Ange användarnamn: 'bealoppan' 
* Ange lösenord:'bealoppan1'
* Klicka på 'Log in'
#### Förväntad utdata
* Du får ett flashmeddelande att du är inloggad
#### Testat: 
| När testat | Test OK |
| ------ | ------ |
|  20/5 | OK   |
|     28/5  |     OK   |
|     1/6  |     OK   |
---
### TC5.6 - Applikationens bygg funktion har en tydlig UI med färgade knappar
> Scenario: En användare vill få en spelliknande upplevelse vid användning av applikationen
> Förutsättning: Användaren är inloggad och har uppladdade bilder inom varje kategori
#### Teststeg / indata
* Klicka på 'build' i huvudmenyn
* Klicka på pilarna för höger / vänster
#### Förväntad utdata
* Du ser bilder på dina plagg i ordning top, pants, shoes
* Knapparna intill varje bild är stora och färgglada med pilsymbol på
#### Testat: 
| När testat | Test OK |
| ------ | ------ |
|     1/6  |     OK   |
---
## UC6 - Nåbarhet över internet

### TC6.1 - Applikationen ska ha en fungerande URL nåbar för alla
> Scenario: En användare vill nå applikationen över internet
> Förutsättning: Applikationen är deployed
#### Teststeg / indata
* Skriv in url ('https://i-am-dressup.netlify.app/') i webbläsaren
#### Förväntad utdata
* Användaren kan nu se och använda applikationen.    
#### Testat: 
| När testat | Test OK |
| ------ | ------ |
|  22/5  |  OK |
|     28/5  |     OK   |
|     1/6  |     OK   |
---
### TC6.2 - Applikationen ska använda sig av https
> Scenario: En användare vill använda en säker applikation
> Förutsättning: Applikationen är deployad på internet
#### Teststeg / indata
* Skriv in url ('https://i-am-dressup.netlify.app/') i webbläsaren
* titta bredvid adressen
* se på hela URLen
#### Förväntad utdata
* Före adressen ska det stå '://https...'
#### Testat: 
| När testat | Test OK |
| ------ | ------ |
|  22/5  | OK  |
|     28/5  |     OK   |
|     1/6  |     OK   |
---
## UC7 - Detekterade buggar

### TC7.1 - Radioknappar vid uppladdning av bilder återställs vid submit
> Scenario: En användare vill kunna ladda upp flera bilder på raken. Detta test testar så att det utan problem går att ladda upp två bilder på raken och att valet av kategorin nollställs och registreras igen vid ett klick.
> Förutsättning: Användaren är inloggad och befinner sig på upload sidan och väljer att ladda upp en liten bildfil (50kb)
#### Teststeg / indata
* Klicka på 'välj fil'
* Välj en bildfil
* Välj kategori 'skor'
* Klicka på 'spara'
* Repetera steg 1-4 
* Klicka på 'closet' i huvudmenyn
* Klicka på 'shoes'
#### Förväntad utdata
* Applikationen visar flash meddelande 'The image was uploaded'
* Applikationen visar flash meddelande 'The image was uploaded' igen
* De två bilderna du precis la upp finns där
#### Testat: 
| När testat | Test OK |
| ------ | ------ |
|  25/5  |  - |
|     29/5  |  OK   |
|     1/6  |  OK   |
---
### TC7.2 - Användaren får flera flashmeddelanden i rad utan att ladda om sidan
> Scenario: En användare vill få meddelanden varje gång en bild laddas upp. Testas då problem med flashmeddelanden gjorde att de inte visades upprepade gånger.
> Förutsättning: Användaren är inloggad och befinner sig på upload sidan och väljer att ladda upp en liten bildfil (50kb)
#### Teststeg / indata
* Klicka på 'välj fil'
* Välj bildfilen
* Välj kategori 'skor'
* Klicka på 'spara'
* Repetera steg 1-4 
#### Förväntad utdata
* För varje gång steg 1-4 görs får användaren flashmeddelande 'The image was uploaded'
#### Testat: 
| När testat | Test OK |
| ------ | ------ |
|  25/5  |  - |
|     29/5  |  OK   |
|     1/6  |  OK   |
---
### TC7.3 - Rendering av error sidor glitchar
> Scenario: Användaren vill kunna växla mellan sidor utan att det flimrar av en 401
> Förutsättning: Användaren är inloggad
#### Teststeg / indata
* Klicka på 'home' i huvudmenyn
* Klicka på 'closet' i huvudmenyn
* Repetera steg 1-4 så snabbt du kan klicka
#### Förväntad utdata
* Ingen sken av andra sidor är closet vyn och home vyn blir synlig
#### Testat: 
| När testat | Test OK |
| ------ | ------ |
|  25/5  |  - |
|     29/5  | OK     |
|     1/6  | OK     |
---
### TC7.4 - Om plagg raderas ska alla outfits som använder den raderas
> Scenario: Användaren ska inte ha kvar outfits där en del / delar av dom är borttagna
> Förutsättning: Användaren är inloggad
#### Teststeg / indata
* Gå till 'closet'
* Välj ut en av applikationens bilder och se till att den finns med som del av en outfit
* Radera den bilden
* Gå till 'outfits'
#### Förväntad utdata
* Outfiten som bilden var en del av är nu borttagen
#### Testat: 
| När testat | Test OK |
| ------ | ------ |
|  25/5  |  - |
|     29/5  |   OK  |
|     1/6  |   OK  |
---
### TC7.5 - Om användaren skriver in en ogiltig url visas 404
> Scenario: Om användaren skriver försöker nå en sida som inte finns visar applikationen en 404 med en länk till startsidan.
> Förutsättning: 
#### Teststeg / indata
* Skriv in url ('https://i-am-dressup.netlify.app/abc') i webbläsaren
#### Förväntad utdata
* Applikationen visar en 404 sida
#### Testat: 
| När testat | Test OK |
| ------ | ------ |
|  25/5  |  OK |
|  25/5  |  OK |
---
### TC7.6 - Användaren håller sig inloggad när sidan laddas om
> Scenario: En användare vill hålla sig inloggad när sidan uppdateras / laddas om i webbläsaren
> Förutsättning: Användaren är inloggad
#### Teststeg / indata
* Befinn dig inloggad på applikationen
* Klicka på uppdatera sidan i webbläsaren
* Klicka på 'account'
#### Förväntad utdata
* Resurser ska fortfarande vara tillgängliga (closet, upload, account)
* I account står det 'welcome, användarnamn'
#### Testat: 
| När testat | Test OK |
| ------ | ------ |
|  25/5  |  - |
|     1/6 |  OK  |
---
### TC7.7 - Om konto raderas raderas alla bilder uppladdade av kontot
> Scenario: En användare raderar sitt konto och alla bilder ska då raderas
> Förutsättning: Användaren är inloggad och har bilder uppladdade
#### Teststeg / indata
* Befinn dig inloggad på applikationen ('bealoppan', 'bealoppan1')
* Klicka på 'account'
* Klicka på 'delete my account'
* Skapa ett nytt konto med samma användarnamn som det raderade ('bealoppan')
* Logga in 
* Tryck på closet
#### Förväntad utdata
* Vid omregistrering med samma användarnamn ska ingenting visas under closet
* (i mongoDB finns nu inte kläder / outfits med owner med samma användarnamn)
#### Testat: 
| När testat | Test OK |
| ------ | ------ |
|     29/5  |  OK  |
|     1/6  |  OK  |
---
## UC8 - Kompletterande tester
> Kommentar: Dessa skrivs under projektets sista iteration, har alltså inte kunnat regressionstesta dessa. Inom denna tester finns tester som testar applikationens säkerhet samt testar sådant som jag insett saknas i testerna ovan. Här kommer det även finnas tester för issues / krav som är märkta som 'optional'.

### TC8.1 - Ogiltig e-post
> Scenario: En användare försöker registrera sig med en ogiltig e-post adress.
> Förutsättning: Du befinner dig på applikationens 'account' sida och är inte inloggad. e-post adressen som anges nedan är inte i bruk.
#### Teststeg / indata
* Klicka på 'register'
* Skriv in uppgifter enligt bilden nedan (lösenord 'kallekallekalle')
![Skärmavbild_2023-06-01_kl._14.02.16](uploads/b025d52b3d6955fb26a6f02d1c953a3d/Skärmavbild_2023-06-01_kl._14.02.16.png)
* klicka på 'register'
#### Förväntad utdata
* Applikationen visar flash meddelande 'Invalid input'
* Formuläret återställs
#### Testat: 
| När testat | Test OK |
| ------ | ------ |
|     1/6  |  OK   |
---
### TC8.2 - Icke-komplett outfit
> Scenario: En användare försöker spara en outfit som inte är komplett (bilder finns inte för varje kategori)
> Förutsättning: Du befinner dig på applikationens 'build' sida och är inloggad. Du har uppladdade bilder för 'tops' och 'shoes' men inte 'pants'
#### Teststeg / indata
* Du ser en vy motsvarande detta:
![Skärmavbild_2023-06-01_kl._14.07.01](uploads/3fce666f3631daf88d817c0b0698e099/Skärmavbild_2023-06-01_kl._14.07.01.png)
* Klicka på 'save look'
#### Förväntad utdata
* Applikationen visar flash meddelande 'Outfit is not complete'
#### Testat: 
| När testat | Test OK |
| ------ | ------ |
|     1/6  |  OK   |
---
### TC8.3 - Användare hålls inloggad (via JWT och cookies)
> Scenario: En inloggad användare laddar om sidan och vill hålla sig inloggad.
> Förutsättning: Du befinner dig inloggad på applikationen.
#### Teststeg / indata
* Titta i inspektions verktyget i webbläsaren (Chrome 113), under Applikation -> Storage -> Cookies
* Du ser detta, eller motsvarande:
![Skärmavbild_2023-06-01_kl._14.09.39](uploads/dda15048505eeab83e2291c24e641f2c/Skärmavbild_2023-06-01_kl._14.09.39.png)
* Du gör en refresh
#### Förväntad utdata
* Kakan finns kvar enligt bilden ovan
* Du är fortfarande inloggad på applikationen
#### Testat: 
| När testat | Test OK |
| ------ | ------ |
|     1/6  |  OK   |
---
### TC8.4 - Användare loggar ut - cookie rensas
> Scenario: En inloggad användare loggar ut och vill inte längre ha sin cookie.
> Förutsättning: Du befinner dig inloggad på applikationen.
#### Teststeg / indata
* Titta i inspektions verktyget i webbläsaren (Chrome 113), under Applikation -> Storage -> Cookies
* Du ser samma vy som bilden i testet ovan.
* Du går till fliken 'account'
* Du klickar på 'log out'
* Du tittar i Applikation -> Storage -> Cookies
#### Förväntad utdata
* Kakan finns inte kvar utan du har denna vyn, eller motsvarande:
![Skärmavbild_2023-06-01_kl._14.12.44](uploads/e3760e7530fba5e436cfadc154272a22/Skärmavbild_2023-06-01_kl._14.12.44.png)
* Du är fortfarande utloggad på applikationen
#### Testat: 
| När testat | Test OK |
| ------ | ------ |
|     1/6  |  OK   |
---
### TC8.5 - Lösenord är inte synliga i databas
> Scenario: Applikationens serversida lagrar inte känsliga uppgifter
> Förutsättning: Användaren 'bealoppan' med lösenord 'bealoppan1' finns registrerad.
#### Teststeg / indata
* Se till att mongoDB är nåbar (använder verktyg i vsCode)
* Titta i mongoDBs flik 'dressup' där applikationens data finns lagrad.
* Gå till -> Users -> Documents
* Klicka på dokumentet med username: 'bealoppan'
#### Förväntad utdata
* Lösenordet är inte 'bealoppan1', det är krypterat.
![Skärmavbild_2023-06-01_kl._14.17.30](uploads/48f34287188dab7d77bc9704e92b622b/Skärmavbild_2023-06-01_kl._14.17.30.png)
#### Testat: 
| När testat | Test OK |
| ------ | ------ |
|     1/6  |  OK   |
---
### TC8.6 - Lösenord hashas och saltas innan lagring
> Scenario: Applikationens serversida lagrar inte känsliga uppgifter
#### Teststeg / indata
* Gå till serversidans källkod (https://gitlab.lnu.se/1dv613/student/be222gr/projects/dressup-server)
* Öppna src -> models -> user.js
#### Förväntad utdata
* Överst i koden finns `import bcrypt from 'bcrypt'`
* Under schemat hashas och saltas lösenordet innan det lagras 
```javascript
// Salts and hashes password before save.
schema.pre('save', async function () {
  this.password = await bcrypt.hash(this.password, 10)
})
```
#### Testat: 
| När testat | Test OK |
| ------ | ------ |
|     1/6  |  OK   |
---
### TC8.7 - Skapa egna kategorier
> Scenario: En användare vill kunna skapa sina egna kategorier.
> Förutsättning: Användaren är inloggad. Inga kategorier utöver de som applikationen haft ursprungligen är skapade redan.
#### Teststeg / indata
* Gå till 'upload'
* Klicka på 'add category' knapp intill befintliga kategorier
* Döp din kategori till 'skirts'
* Klicka på 'spara'
* Välj en bildfil att ladda upp
* Välj kategori 'skirts'
* Klicka på 'upload'
* Klicka på 'closet'
* Klicka på din nyskapade kategori 'skirts'
#### Förväntad utdata
* Du får ett flashmeddelande att 'image was uploaded'
* Under closet finns kategorin som en valbar knapp
* Du klickar på 'skirts'
* Din nya uppladdade bild finns där
#### Testat: 
| När testat | Test OK |
| ------ | ------ |
|   1/6  |  0  |
---
### TC8.8 - Ha en avatar
> Scenario: En användare vill kunna ha en profilbild / avatar.
> Förutsättning: Användaren är inloggad.
#### Teststeg / indata
* Gå till 'account'
* Klicka på 'add avatar' knapp
* Välj din avatar-bild
* Klicka på 'spara'
#### Förväntad utdata
* Du får ett flashmeddelande att 'avatar was saved'
* Du ser nu din avatar-bild intill ditt namn under 'account'
#### Testat: 
| När testat | Test OK |
| ------ | ------ |
|   1/6  |  0  |
---
### TC8.9 - Applikationen är en PWA
> Scenario: En användare vill kunna ladda ner applikationen till sitt skrivbord.
#### Teststeg / indata
* Skriv in applikationens url i webbläsaren (Testas i chrome v.113) ('https://i-am-dressup.netlify.app/')
* Klicka på ladda ned
* Spara applikationen i din dock / på skrivbordet
#### Förväntad utdata
* Applikationen med logo finns där
* Applikationen går att öppna, stänga, använda som vanligt
#### Testat: 
| När testat | Test OK |
| ------ | ------ |
|   1/6  |  OK |
---
# Automatisk enhetstest:
## UC9.0 - LookPart
| Test | När testat | Test OK |
| ------ | ------ |------ |
|  TC9.1 'renders "No item added..." when allShoes is null'|     30/5 & 1/6 |  OK  |
|  TC9.2 'renders "No item added..." when allPants is null'|     30/5 & 1/6  |  OK  |
|  TC9.3 'renders "No item added..." when allTops is null'|     30/5 & 1/6  |  OK  |
---
