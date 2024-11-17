> I kravspecifikationen beskriver du din applikations olika krav.

## 1. Funktionella krav (Frivilligt)
>Om du har ett behov av att skriva något eller några krav mer i ett sammanhang till exempel som användningsfall (use cases) kan det vara klumpigt att göra det i form av ”issues”. Om du vill kan du i så fall lägga in ett eller flera funktionella krav i kravspecifikationen. Delar av ditt krav kan då länkas till respektive issue i din backlog.

* Användaren ska kunna ha och hantera ett konto på webbapplikationen (#2, #3)
* Användaren ska kunna ladda upp sina egna bilder till applikationen och lägga dem i kategorier (#5, #6, #10)
* Användaren ska kunna bygga och spara outfits från bilder på sina egna kläder (#7)
* Applikationen ska ha en spelliknande design (#13, #9, #8)
* Användaren ska kunna se sina kläder för varje kategori samt se sina sparade outfits (#7, #11)
* Användaren vill kunna se kläderna på sig själv och ska därför kunna ladda upp en bild på sig själv som avatar samt se hur en specifik outfit ser ut på (#14, #15)

## 2. Ickefunktionella produktkrav (non-functional product requirements)

>Definiera de kvalitetskrav som finns i din applikation. Kvalitetskrav genomsyra ofta hela utvecklingen och påverkar systemet som en helhet. Det går därför oftast inte att hantera dem som ett enskilt ”issue”. Glöm inte bort att fundera över testbarhet när det gäller dina kvalitetskrav. Det kan också finnas en poäng i att ytterligare analysera ev. olika typer av användare i systemet.

* Applikationen ska vara nåbar över internet och använda sig av https (#9)
* Applikationen ska vara en PWA (därmed gå att ladda ner) (#12, #9)
* Applikationen ska hantera inloggninsuppgifter på ett säkert sätt (#4, #9)
* En användare ska själv kunna hantera och fullständigt radera sitt egna konto (#4)
* Implementationen ska följa god kodstandard

## 3. Organisationskrav (non-functional organizational requirements)

>Krav kring hur du ska arbeta och hur utvecklingen ska ske. Exempel på krav kan vara programspråk, utvecklingsmiljö, och/eller vilka plattformar systemet ska köras/levereras på.

* Ramverk för klientsidan ska vara React
* Applikationen ska utvecklas i Visual Studio Code
* Veckovis planering av arbete läggs upp
* Känsliga uppgifter ska inte versionshanteras

### 3.1 Versionshantering

>Beskriv din versionshanteringsstrategi och om, och i så fall vilket arbetsflöde du tänker använda.

* Jag kommer pusha koden till: https://gitlab.lnu.se/1dv613/student/be222gr/projects/dressup

### 3.2 Kodstandard

>Beskriv vilken kodstandard du tänker använda och dokumentera vilka avsteg du kommer att göra från denna.

### 3.3 Koddokumentation

>Beskriv hur du kommer att arbeta med dokumentation av din kod och om detta kommer att generera någon extern dokumentation av din applikation (exempelvis API-dokumentation).


## 4. Externa krav (non-functional external requirements)

### 4.1 Etiska krav

>Vilka eventuella etiska förhållningsregler och krav har din applikation? Är det moraliskt försvarbart att skapa den applikation du tänker dig skapa? Finns det någon individ som kan komma till skada fysiskt eller känslomässigt av din applikation? Vad kan hända om applikationen brister i funktion eller säkerhet? Finns det miljö eller samhälleliga aspekter som bör beaktas?

### 4.2 Lagar & Standarder

>Kommer du att hantera användaruppgifter? Om så, hur kommer du att hantera dessa personuppgifter och hur kommer du att upplysa användaren om att detta görs och hur användaren går tillväga för att radera dessa i enlighet med GDPR.
