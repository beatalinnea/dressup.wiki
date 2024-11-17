## **Sprint backlog iteration 3 (kursvecka 5)** 

## **Analys av föregående iteration:**
Föregående iteration kändes det som att jag kom igång ordentligt med min applikation. Jag började bygga upp klientsidans kod i React, för att få en grundstruktur. Det gick delvis ganska smidigt, att börja implementera React komponenter tog i sig kortare tid än förväntat - men problem som uppstod på vägen drog ut processen... Några exempel:    
Jag skapade ett input fält för användaren att ladda upp bilder från sin dator in till applikationen, mitt första steg var att jag då ville att den valda bilden skulle visas i klienten. Paketet react-file-base64 hittade jag till slut.     
Jag försökte få till routing i React, tutorials jag tog del av var lite utdaterade och fick därför vrida och vända på det ganska länge för att få det rätt.       
Jag skapade även en väldigt simpel express applikation, med en egen kodbas och som ett separat projekt, där jag kommer ha min server kod, troligtvis både hantera användare (autentisering och auktorisering) samt som ett api med kontakt mot databas för sparande av bilder. Jag fastnade ett antal timmar med att få till CORS-header när jag försökte mig på en fetch mot express applikationen.     

#### Tidsrapport

| Uppgift | Krav | Teststatus | Skattad tid | Verklig tid |
|---------|------|------------|-------------|-------------|
| Veckans stand-up |  |  | 1 | 1 |
| Backend, struktur med api routes, controllers och models | #18 |  | 8 | 7 |
| Konfigurera mongoDB databas / models | #18 |  | 6 | 7|
| Skapa kategorier som egenskap/attribut för bilder | #10 |  | 6 | 5 |
| Skapa sida som visar alla bilder från databas | #11 | TC2.1(❌) | 4 | 4 |
| Välj att bara visa bilder från respektive kategori | | TC2.2(✅) | 4 | 7 |
| Skapa fält för inloggning | |  | 8 | - |
| Skapa builder där man kan bläddra mellan plagg per kategori | |  | | 8 |
| Manuell testning |  |  | 2 | 1 |
| Skapa nästa veckas sprint backlog |  |  | 1 | 1 |
| … | … | … | … | … |
|  |  | Summa | 40 | 41 |
|  |  | Tid sedan föregående iteration |  | 133 |
|  |  | Tid totalt i projektet |  | 174 |
