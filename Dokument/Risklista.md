## Ohanterade:

## Hanterade:

### Samspel mellan klient och server
> Uppdatering: 24/4    
> Lägger denna risk som hanterad, då jag dels fått hjälp att förstå att jobba mot min backend mer som ett API och inte som en serverrenderad MVC applikation. Jag bygger upp mina routes i React, som en SPA applikation, och när användaren gör ett visst val så anropar klienten servern med en HTTP request, exempelvis för att visa bilder.

| Risknamn | Beskrivning | Sannolikhet (1-5) | Konsekvens (1-5) |
|---------|------|------------|-------------|
| Samspel mellan klient och server | Hur express routes samspelar med mina pages i react | 5 | 5 |

* Konsekvens: Det är nödvändigt för applikationen att routes och views stämmer överens, jag har aldrig skrivit backend kod i express som ska samspela med frontend koden i react.
* Bevakningsstrategi: Hantera routing och få till ett exempel tidigt.
* Konsekvensstrategi: Se tutorials, be om hjälp.
* Sannolikhetsstrategi: För att undvika detta, förstå ordentligt hur man gör.

### Egna bilder
> Uppdatering: 24/4    
> Jag gör bilderna till base64 format och kan nu rendera dom i klienten, vilket bör innebära att jag kan spara dom i databas på serversidan och hämta dom igen från klienten och visa dom, utan problem..

| Risknamn | Beskrivning | Sannolikhet (1-5) | Konsekvens (1-5) |
|---------|------|------------|-------------|
| Egna bilder | Problem gällande att användaren ska kunna ladda upp egna bilder till applikationen | 3 | 5 |

* Konsekvens: Applikationen blir inte användarvänlig om det är svårigheter att ladda upp bilder.
* Bevakningsstrategi: Utvecklare, jag, är ansvarig och behöver testa så att olika typer av bildfiler går att ladda upp.
* Konsekvensstrategi: Identifiera fel som kan inträffa för att presentera dessa för användaren.
* Sannolikhetsstrategi: Testa mycket.

### React
> Uppdatering: 15/5    
> Jag har kommit långt in i min implementation och ser inte längre detta som en risk.

| Risknamn | Beskrivning | Sannolikhet (1-5) | Konsekvens (1-5) |
|---------|------|------------|-------------|
| React | Utvecklaren (jag) behöver lära mig hur jag använder mig av React som frontend ramverk | 5 | 2 |

* Konsekvens: Lång tid att implementera min kod då jag lär mig ett nytt ramverk.
* Bevakningsstrategi: Utvecklare, jag, är ansvarig att lära mig hur det fungerar och hur jag jobbar mot det och vara vaksam över vad som känns rimligt att kunna implementera inom given tidsram.
* Konsekvensstrategi: Ta tid för lärande tidigt.
* Sannolikhetsstrategi: Ta tid för lärande tidigt.

### JWT
> Uppdatering: 15/5    
> Jag har utvecklat mitt API och min frontend för att göra anrop med JWT.

| Risknamn | Beskrivning | Sannolikhet (1-5) | Konsekvens (1-5) |
|---------|------|------------|-------------|
| JWT | Användande av JWT för att logga in och hålla användare inloggad | 4 | 5 |

* Konsekvens: En användare behöver vara inloggad i applikationen för att kunna använda den, kan inte spara ex. session cookie på serversidan eftersom det ska ske på klienten. Tänker att jag använder mig av JSON web token vid requests mot servern. Jag har aldrig använt mig av det tidigare.
* Bevakningsstrategi: Har redan nu börjat sätta mig in i hur jag ska gå till väga.
* Konsekvensstrategi: -
* Sannolikhetsstrategi: Påbörja implementation av JWT så fort det är möjligt.


### Driftsättning
> Uppdatering: 30/5    
> Min backend är nu driftsatt på cscloud / NGINX och min frontend är driftsatt på netlify och fungerar.

| Risknamn | Beskrivning | Sannolikhet (1-5) | Konsekvens (1-5) |
|---------|------|------------|-------------|
| Driftsättning | Driftsättning av applikationen | 4 | 5 |

* Konsekvens: Applikationen ska vara driftsatt och gå att nå över internet enligt projektets vision och målet med applikationen.
* Bevakningsstrategi: Utvecklare, jag, är ansvarig att hantera mitt projekt som jag "ska" och förhoppningsvis undvika problem.
* Konsekvensstrategi: Driftsätt i ganska tidigt skede för att undvika att få problem som inte hinns med att lösas.
* Sannolikhetsstrategi: Ta tid för lärande tidigt.

### ~~Användande av externt API~~
> Uppdatering: 30/5    
> Inte längre en ansedd risk då till en början var även tanken att klienten tar emot en användares uppladdade bild och skickar den till ett API (remove.bg) som klipper ut bakgrunden från bilden och att klienten efter det skulle skicka den redigerade bilden till servern. Detta steg blev aldrig av, då detta API och liknande tjänster hade en kostnad efter visst antal anrop. Jag bestämde mig för att det inte var nödvändigt för applikationens funktionalitet samt för att jag i alla fall vet hur jag hade gjort det, det handlar om att skicka en post request mot ett API och få tillbaka ett respons. Men inom ramen för kursen valde jag att inte signa upp mig på någonting eller betala för detta.

| Risknamn | Beskrivning | Sannolikhet (1-5) | Konsekvens (1-5) |
|---------|------|------------|-------------|
| Användande av externt API | Problem kring användande av API som resurs | 3 | 4 |

* Konsekvens: Applikationen kommer förlita sig på ett API som redigerar bilder. Utan detta skulle applikationens design inte vara särskilt tilltalande.
* Bevakningsstrategi: Utvecklare, jag, är ansvarig att se till att använda mig av APIet korrekt och se så att APIet fungerar.
* Konsekvensstrategi: Att kontrollera att APIet fungerar, och om det inte gör det, hantera det.
* Sannolikhetsstrategi: Använda mig av ett väl känt API med tydlig dokumentation.

### Bildproportioner
> Uppdatering: 1/6            
> Jag har stilregler för bilderna som laddas upp.
| Risknamn | Beskrivning | Sannolikhet (1-5) | Konsekvens (1-5) |
|---------|------|------------|-------------|
| Bildroportioner | Bilder visas med olika proportioner, matchar inte | 4 | 3 |

* Konsekvens: Eftersom olika plagg har olika bredd och längd kan det bli svårt att visa dem på ett enhetligt sätt.
* Bevakningsstrategi: Testa olika kombinationer, väg vilket tillvägagångssätt som blir bäst.
* Konsekvensstrategi: Testa hur bilder passar med varandra i tidigt skede.
* Sannolikhetsstrategi: Låt designen vara lekfull på ett sätt som inte förväntar sig en helt verklighetsenlig visning av bilder på plagg.


