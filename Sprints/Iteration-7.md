## **Sprint backlog iteration 7 (kursvecka 9)** 

## **Analys av föregående iteration:**  
Förra veckan hade jag muntlig examination och pluggade inför den, läste i kurslitteraturen och gick igenom videos och dokument under kursens lärresurser. Jag la även till funktionalitet för att kunna radera sitt konto samt jobbade en hel del med flashmeddelanden och error pages, samt för vyn att ändras beroende på om användaren är inloggad eller inte. Jag stötte på en del buggar då man som inloggad ibland kan det blinka till för en kort kort stund att man ser en error sida innan den rätta sidan visas. Även flashmeddelanden fungerar bra men det blir problem om man är kvar på samma page och det ska komma ett till meddelande, då visas det nya inte. Sedan driftsatte jag min backend på cscloud, installerade helmet och städade upp den koden. Jag driftsatte min frontend på netlify och den är nu nåbar där (https://i-am-dressup.netlify.app/)

#### Tidsrapport

| Uppgift | Krav | Teststatus | Skattad tid | Verklig tid |
|---------|------|------------|-------------|-------------|
| Veckans stand-up |  |  | 1 | 1 |
| Om raderar konto, alla dens bilder ska raderas | #3 | TC7.7(OK) | 1 | 2 |
| Om bild raderas, radera outfits där den finns |  | TC7.4(OK) | 1 | 2 |
| Flashmeddelanden fixa buggigt | #24 | TC7.2(OK) | 6 | 2 |
| Error pages fixa buggigt |  | TC7.3(OK) | 6 | 1 |
| Radioknappar fixa buggigt |  | TC7.1(OK)  | | 3 |
| Spara user i local storage vid reloads* | #25 |  | 1 | 4 |
| Stila error pages och startsida, om-sida, info |  |  | 3 | 2 |
| Dokumentera kod |  |  | 5 | 4 |
| Automatiskt enhetstest (Jest) |  |  | 5 | 4 |
| Skapa tester för hittade buggar (radioknappar upload, flashmed. i rad, error sidor glitchar) |  |  | 1 | 1 |
| Skapa nästa veckas sprint backlog |  |  | 1 |  1 |
| Editera wiki, beskrivningar, arkitekturbild |  |  | 5 | - |
| Gör om fetch, inte kategorispecifikt (kategorier mindre hårdkodade) |  |  | 5 | -  |
| Sätt upp ny ESlint config till frontend |  |  | | 1|
| Gör veckans testning |  |  | | 1 |
| Logga ut användare om invalid token |  |  | | 4 |
| Försök få till kaka från servern istället | #25 |  | | 5 |
| JSON res beskrivning av API |  |  | | 1 |
| Skapa felmeddelanden och felhantering  för alla fetch metoder|  |  | | 3 |
| … | … | … | … | … |
|  |  | Summa | 41 | 42 |
|  |  | Tid sedan föregående iteration |  | 297 |
|  |  | Tid totalt i projektet |  | 339 |

* Sedan försökt med cookies, serverrenderade. Ej fungerat.
