## **Sprint backlog iteration 6 (kursvecka 8)** 

## **Analys av föregående iteration:**  
Jag stötte på många oväntade problem som jag fick lägga till i förra veckans sprint backlog. Jag hade en bugg då man valde att spara en outfit från Outfit Builder så sparades värdena på föregående bilder istället för det man valt att spara. Jag stötte också på problemet att om en användare har en sparad outfit som innehåller en bild som man väljer att tabort så är den inte nåbar längre hos databasen och ger därför en 404, jag valde då att ha en default bild ("image not found") som visas. Jag insåg också att applikationen gjorde dubbla anrop, ett problem med hur komponenterna laddades in (?) och fick flytta den funktionaliteten för att göra en fetch mot API / servern när man klickar på logga in knappen (ytterligare funktionalitet ska finnas där). Jag hade även inte planerat in testning samt skapade fler testfall för att täcka in fler av mina krav, efter att ha tagit del av lärresurser och insett att jag hade mer att göra på den fronten. Jag lyckades göra anrop mot min server / API och autentisera med JWT, delvis från exempel från 1dv026 och från Youtube, netninja, https://github.com/iamshaunjp/MERN-Auth-Tutorial/blob/lesson-17/.

#### Tidsrapport

| Uppgift | Krav | Teststatus | Skattad tid | Verklig tid |
|---------|------|------------|-------------|-------------|
| Veckans stand-up |  |  | 1 | 1 |
| Muntlig examination |  |  | 1 | 1 |
| Skapa flashmessages när lämpligt för användaren | #24 | TC5.3 (✅), TC5.4 (✅), TC5.5 (✅) | 6 | 8 |
| Användaren ska kunna radera sitt konto | #3 | TC1.4 (✅) | 2 | 2 |
| Skapa felsidor för när en icke-autentiserad användare söker resurser den ej inte ska ha tillgång till | #20 | TC4.2 (✅) | 4 | 2 |
| Ta bort knappar i huvudmenyn som en icke-autentiserad användare inte ska ha tillgång till | #20 | TC4.1 (✅) | 4 | 5 |
| Driftsätt backend på cscloud / NGINX (Risk: "Driftsättning") |  |  | 8 | 3 |
| Driftsätt frontend på netlify (Risk: "Driftsättning")| #9 | TC6.1 (✅) | 8 | 2 |
| Påbörja Quality Assurance |  |  | 6 | - |
| Skapa ny bild för applikationens arkitektur |  |  | 1 | - |
| Skapa nästa veckas sprint backlog |  |  | 1 | 1 |
| Plugga inför munta, lärresurser & kurslitteratur |  |  |  | 8 |
| Gå igenom krav och koppla till tester i product backlog |  |  |  | 2 |
| Skapa fler tester, varje krav testas, gör veckans tester |  |  |  | 3 |
| API returnerar bara inloggad användares bilder |  |  |  | 1 |
| Städa kod, radioknappsbugg, miljövariabler |  | TC2.4 (❌)  |  | 2 |
| … | … | … | … | … |
|  |  | Summa | 40 | 41 |
|  |  | Tid sedan föregående iteration |  | 256 |
|  |  | Tid totalt i projektet |  | 297 |
