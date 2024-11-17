# Testrapport iteration 2
> Datum: 24/4      
> Typ av test: Manuell testning         
> Testas i: utvecklingsmiljö          
> Version: 0.1.1

>## Testrapport


| Test      | UC1 |
| --------- |:----:|
| TC1.1     | 0 |
| TC1.2     | 0 |
| TC1.3     | 0 |
| TC1.4     | 0 |
| PASS      | 0 |

## Kommentar:
UC1 ännu inte testbart då ingen funktionalitet för inloggning finns tillgänglig.    

| Test UC2  | a | b | c | d |STAT|
| --------- |---|---|---|---|----|
| TC2.1     | OK |- |- ||FAIL|
| TC2.2     | 0 | 0 |  |  |FAIL|
| TC2.3     | 0 | 0| 0 | 0 |FAIL|
| Total     ||||| 0/3|


### Kommentarer

Fortfarande tidigt inne i implementation, struktur fortfarande lös och systemet inte särskilt testbart. Testat UC2 TC2.1 "Upload image to application" på localhost port 3000. Användaren kan välja och ladda upp en bild från sin dator. Den valda bilden visas på klienten. Klienten gör ett anrop mot servern (localhost:5000) i samband med uppladdning av fil, för att testa fetch. JSON responset med exempel visas i klienten. Systemet har ännu ingen koppling mot databas. Nästa iteration sker testning av testbara delar från UC1 och UC2.
