## Quality Assurance: Problem Utvärdering
### Som en del av quality assurance, utöver projektets testrapportering, samlas här problem jag ser i min applikation/mitt projekt - varför de är ohanterade och / eller hur jag har hanterat dem.

- Anrop görs för varje kategori.      
Min applikation gör anrop mot min server / API för varje klädkategori för att i sin tur spara dessa på klientsidan. Nu i efterhand hade jag hellre sett färre anrop mot min server och istället hanterat sorteringen in till kategorier på klientsidan - efter hämtningen av alla bilder/plagg. I ett tidigt skede av implementationen av min applikation hade jag implementerat det så - men valde att göra avsteg från det. Nu inser jag att för att ha kategorierna mindre hårdkodade hade jag hellre skött detta på klientsidan, sedan självklart erbjuda funktionalitet hos mitt API att kunna hämta bilder/plagg från en specifik kategori som anges i anropet. Detta hade även minskat på duplicering av kod då hämtandet av olika kategorier skapat flera i princip likadana metoder hos min serversidas kod.

- Kategorier bör vara mindre hårdkodade.          
Detta hänger ihop med problematiken angiven i punkten ovan. Jag hade velat ha mina kategorier i en samling i en egen context fil där det även skulle erbjudas funktionalitet för att lägga till och kunna hantera egenvalda kategorier. Nu görs hårdkodade anrop mot de redan innan angivna kategorierna. Användaren var tänkt kunna ha funktionalitet för att skapa egna kategorier. Detta hade kunnat lösas genom att samla dom och hantera dem på ett sätt som skulle främja att detta skulle ske mer dynamiskt.

- När plagg raderas så raderas alla sparade outfits med det plagget.            
På serversidan så har jag min clothes controller som direkt vid radering av ett visst plagg/bild anropar en metod från outfits controller. Jag hade problem med att i stället skicka anropet vidare i en middleware på serversidan, att undvika att importera en controller i en annan controller.

- När användare raderas raderas plagg och outfits.           
Detta är samma problem som punkten ovan, min user controller anropar direkt metoder från clothes controller och outfits controller.

- Användande av externt API.           
Min tanke från början var att jag skulle använda mig av ett API som raderar bakgrunden på samtliga bilder innan de sparas i databas, detta ströks pga alla APIer jag hittade krävde betalning. Jag valde att inte implementera detta steg då jag inte ansåg att det var nödvändigt för applikationens funktionalitet, samt att det skulle innebära ett fåtal rader extra kod - men jag ansåg inte att jag ville göra det på grund av registrering och betalning hos det externa APIet (det som var mest aktuellt och som jag hade i åtanke att använda var remove.bg)

- Avatar.          
Tanken från början var också att användaren skulle kunna ha en avatar, att ladda upp en bild och sedan kunna "se" eller visualisera kläderna på sin avatar. Detta var för stort för mig att alls hinna med inom ramen för kursen och jag var tvungen att ta ett avsteg från den planen. Detta insåg jag i ett ganska tidigt skede av projektet.

- Tester.        
Tester har skapats under tiden och därför är en del av dem testade färre gånger än andra. Vissa tester har förändrats under tiden som applikationen har utvecklats, detta finns i så fall kommenterat. En del tester har tillkommit i slutskedet av projektet och har därför inte hunnit regressionstestats.

- Krav.         
Mina krav har jag också omvärderat, omformulerat och omprioriterat under projektets gång. Några av kraven har jag insett inte varit testbara och behövt omformulera, en del av dem har jag behövt ändra till optional - En del issues har raderats under tiden då jag velat skriva om dem för att matcha kraven, och därför kan det tyvärr finnas glapp för vissa nummer bland mina issues. 