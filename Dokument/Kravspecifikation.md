## 1. Funktionella krav
>Kraven här finns kopplade mot issues och i product backlog syns även vilka tester som är kopplade mot respektive krav.

* Användaren ska kunna registrera sig, skapa ett konto, på applikationen (#2)
* Användaren ska kunna logga in och logga ut (#29, #19)
* Användaren ska kunna radera sitt konto (#3)
* Användarens inloggningsuppgifter ska hanteas på ett säkert sätt, lösenord ska hashas och saltas med bcrypt (#4)
* Användaren ska kunna ladda upp egna bilder till applikationen (#5)
* Användaren kan radera sina uppladdade bilder (#27)
* Varje bild som laddas upp måste läggas i en kategori (#5)
* En inloggad användare ska kunna komponera och spara outfits (#7)
* Applikationen ska ha en spelliknande design (En tydlig UI och stora färgade knappar) (#8)
* Applikationen ska vara nåbar över internet (#9)
* Applikationen ska ha kategorier för olika plagg (#10)
* Användaren ska kuna se en överblick av alla kläder samt för varje kategori (#11)
* Applikationen ska ha en förstasida med en beskrivning av applikationen (#13)
* Applikationen ska erbjuda ett formulär för uppladdning av bilder (#16)
* Applikationen ska ha en ständigt synlig huvudmeny, navbar (#17)
* Applikationen ska inte erbjuda funktionalitet som kräver autentisering för en icke-inloggad användare (#20)
* Applikationen renderar error sidor för 401 och 404 (#28)
* När användaren loggar in blir knapp för att logga ut synlig (#22)
* Användaren kan se sina samlade sparade outfits (#23)
* Applikationen ska vara en PWA  (#12)
* (Användaren ska kunna ha en egenvald bild som avatar (#15)) - optional
* (Användaren ska kunna skapa egna kategorier #21)) - optional

## 2. Ickefunktionella produktkrav (non-functional product requirements)

>Kvalitetskrav för applikationen. Många av dessa kopplade till issues eller berör vissa issues.

* Implementationen ska följa god kodstandard (Automatisk testning ESLint, #26)
* Tydliga felmeddelanden ska visas för användaren vid behov (#24)
* Applikationen ska använda sig av https (#9)
* Applikationen ska lagra och hantera lösenord med bcrypt (#3)
* Registrerade anvädnare ska sparas i MongoDB (#19)
* Användarens egna uppladdade bilder ska sparas i MongoDB (#18)

## 3. Organisationskrav (non-functional organizational requirements)

>Krav kring hur arbetet och utvecklingen ska ske.

* Applikationen ska byggas med en MERN stack
* Applikationen ska utvecklas i Visual Studio Code
* Veckovis planering av arbete ska läggs upp genom sprint backlogs
* Känsliga uppgifter ska inte versionshanteras
* Känsliga uppgifter eller nycklar ska vara miljövariabler
* Applikationen ska vara nåbar via Netlify
* Applikationen ska använda sig av Helmet och inte lagra känslig data i klienten, för att skydda mot XSS och CSRF

### 3.1 Versionshantering

>Min versionshanteringsstrategi och arbetsflöde.

Jag har två separata kodbaser, en för min frontend och en för min backend. Projekten finns tillgängliga nedan. I båda fallen gör jag commits lokalt på min dator som jag sedan direkt pushar mot main branch.
* Frontend projekt: https://gitlab.lnu.se/1dv613/student/be222gr/projects/dressup
* Backend projekt: https://gitlab.lnu.se/1dv613/student/be222gr/projects/dressup-server
* Känsliga uppgifter hanteras som miljövariabler och versionshanteras inte

### 3.2 Kodstandard

* I mitt backend projekt i Express / Node.js använder jag mig av LNUs config av ESLint som bekant sedan tidigare.
* I mitt frontend projekt i React, skapat med create-react-app, har jag konfigurerat ESLint med dessa "eslint:recommended", "plugin:react/recommended" för att följa kodstandard (https://www.npmjs.com/package/eslint-plugin-react) samt satt några egna regler då jag tillexempel använde mig av emotion för att stila mina react komponenter och behövde göra det möjligt att ha css som en property i mina taggar. Jag fick även genomgående problem i koden då ESLint ville att jag skulle ha flera dependencies i mina useEffect hooks. Märkte att det inte fungerade, då jag fick problem med att mina komponenter omrenderades alldeles för ofta och fastnade i loopar.     
![lint-rules](uploads/d0de1aa691335c7d5cedbce8daee3ee2/lint-rules.jpg)

### 3.3 Koddokumentation

* Jag använder mig av JSDoc i båda av mina kodbaser, även om den ser lite annorlunda ut i mitt React projekt mot hur jag skrivit tidigare så dokumenterar jag varje komponent och metod. 
* För min server, API, har jag även ett response med beskrivning av mina endpoints och vilka metoder som finns tillgängliga samt vad de är till för. (https://cscloud7-134.lnu.se/dressup/api/v1). Se projektets readme.MD fil (https://gitlab.lnu.se/1dv613/student/be222gr/projects/dressup-server)


## 4. Externa krav (non-functional external requirements)

### 4.1 Etiska krav

* Bara den inloggade användaren själv kan se och hantera sina egna uppladdade bilder, och ingen annans.
* Applikationen innebär ingen interaktion med andra användare där etiska faktorer så som yttre påverkan av andra användare behöver tas i beaktning. Applikationen är endast en tjänst för personligt bruk.
* Att applikationen skapas och finns innebär inte någon risk för att en individ kommer till skada eller att den skapas i ett tveksamt syfte.
* Applikationen har en brist då den bör erbjuda funktionalitet för att inte acceptera cookies, denna funktionalitet finns inte och applikationen kommer att använda sig av cookies om man väljer att använda applikationen. Information om hur applikationen använder personuppgifter och kakor står angivet direkt på applikationens startsida men jag anser att det är en brist att inte få en faktiskt input av ett OK från användaren.

### 4.2 Lagar & Standarder

* På applikationens startsida står det att applikatonen använder sig av cookies. Detta är en förutsättning för att kunna använda applikationen i detta skede. 
* På applikationens startsida anges det att applikationen lagrar personuppgifter med en förklaring till varför detta krävs för applikationens funktionalitet, detta enligt GDPR och att låta användaren vara medveten om att uppgifter som anges vid registrering kommer att lagras.
* Användaren kan själv enkelt hantera sitt konto och då logga in och logga ut från applikationen samt radera sitt konto.
* När användaren raderar sitt konto så raderas allt av användarens spår i databasen, inloggningsuppgifter samt alla användarens uppladdade bilder.
* Användarens lösenord krypteras, hashas och saltas, innan de lagras i systemets databas. Endast användaren själv känner till sitt lösenord.
* Applikationen autentiseras med JSON web tokens vilket sparas i en httpOnly kaka som inte kan läsas tillbaka eller manipuleras av kod på klientsidan.
* Både serversidan och klientsidan använder sig av HTTPS vilket innebär att trafiken däremellan, vilket är den enda som sker, är krypterad.
