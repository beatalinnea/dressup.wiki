## **Sprint backlog iteration 8 (kursvecka 10)** 

## **Analys av föregående iteration:**
Föregående iteration fick jag ordning på några detekterade buggar samt skrev testfall för dem. Jag hann fixa till sådant som inte fungerade helt bra i applikationen. Jag fick hålla på ett bra tag med att försöka skicka med cookie i mitt respons från servern och fick aldrig till att skicka med dem efter en reload vid anrop från klienten. Jag har nu sparat användaren i local storage, för att behålla en användare inloggad, men jag funderar på att helt ta bort den funktionaliteten och bara dokumentera HUR jag hade gjort för att skicka med cookien från servern och att jag inte lyckas begripa varför det inte fungerar. Jag har skrivit om problemet i slack och kommer behöva ta hjälp att felsöka av en klasskamrat som erbjudit hjälp. 
- Jag använde cookie-parser i min server.js config innan vi går vidare till mina routes
- Jag skapade en endpoint för att kolla om cookien (med JWT) är giltig
- När man loggar in sätts en kaka med res.cookie, HttpOnly samt att den lever i 1 dag
- I responsen från servern vid inlogg kan jag se kakan i Set-Cookie response headern i webbläsaren
- Vid omladdning har jag en useEffect hook som körs vid rendering och då görs ett anrop mot endpointen för att kolla om kakan är giltig. I anropet från klienten skriver jag credentials: include
- I min request header kan jag inte se någon kaka
- Metoden som tar emot requesten på servern hittar ingenting i req.cookies (borde nås här via cookie-parser).            
      
UPD: Jag fick hjälp av cookie problemet ovan av klasskamrat, en lång felsökning som i sin tur krävde en ny felsökning när applikationen var driftsatt. Men tillslut gick det vägen.

#### Tidsrapport

| Uppgift | Krav | Teststatus | Skattad tid | Verklig tid |
|---------|------|------------|-------------|-------------|
| Res.cookie från servern... Försök igen, felsök |  |  | 5 | 9 |
| readme.MD filer |  |  | 4 | 1 |
| Dokumentera kod, buggar, brister (i frontend kod, gå igenom, kommentera) |  |  | 4 | 2 |
| Dokumentera kod, buggar, brister (i backend kod, gå igenom, kommentera) |  |  | 4 | 2 |
| Pusha upp allt senaste till cscloud och netlify |  |  | 2 | 1 |
| Quality Assurance, sluttesta allt |  |  | 3 | 3 |
| Dokumentera buggar, brister, del av QA (i text) |  |  | 4 | 2 |
| Projektbeskrivningar i wiki |  |  | 3 | 5 |
| Ny arkitekturbild |  |  | 1 | 1 |
| Gör inspelning av applikation |  |  | 1 | 3 |
| Skriv slutrapport / post mortem |  |  | 8 | 9 |
| Merge request |  |  | 1 | 1 |
| Skriv rent testrapport / testspecifikation |  |  | | 2 |
| Förbättra error-handling i frontend |  |  | | 1 |
| Ordna paginering till samtliga endpoints i API |  |  | | 2 |
| Skapa logo och header till manifest.json (PWA) |  |  | | 1 |
| Redigera frontend innehåll och CSS |  |  | | 2 |
| … | … | … | … | … |
|  |  | Summa | 40 | 47 |
|  |  | Tid sedan föregående iteration |  | 339 |
|  |  | Tid totalt i projektet |  | 386 |