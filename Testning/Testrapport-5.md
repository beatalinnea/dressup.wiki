# Testrapport iteration 5
> Datum: 14/5 och 15/5       
> Typ av test: Manuell testning       
> Testas i: utvecklingsmiljö         
> Version: 0.1.4   
  

## Testrapport


| Test      | UC1 |
| --------- |:----:|
| TC1.1     | 0 |
| TC1.2     | 0 |
| TC1.3     | 0 |
| TC1.4     | 0 |
| PASS      | 0 |

### Kommentarer

Testsviten UC1 är ännu inte testbar, applikationen har ännu inte funktionalitet för inloggning.

| Test UC2  | a | b | c | d |STAT|datum|
| --------- |---|---|---|---|----|----|
| TC2.1     | OK | OK |-||FAIL|14/5|
| TC2.2     | OK| OK|  |  |OK|14/5|
| TC2.3     | OK | OK | OK |  |OK|15/5|
| TC2.4     | - | OK|-|- |FAIL|14/5|
| TC2.5     | OK | OK|| |OK|14/5|
| TC2.6     | OK | OK|||OK|14/5|
| Total     ||||| 4/6||

### Kommentarer

Testsviten UC2 failar på 3/6 tester främst på grund av att applikationen ännu inte har några flashmeddelanden som informerar användaren om vad som hänt.

| Test UC3  | a | b | c | d |STAT|datum|
| --------- |---|---|---|---|----|----|
| TC3.1     | OK | OK |OK | OK | OK|14/5|
| TC3.2     | OK |  | |  | OK|14/5|
| Total     ||||| 2/2||


### Kommentarer

Testen inom testsviten UC3 passerar.

| Test UC4  | a | b | c |STAT|datum|
| --------- |---|---|---|---|----|
| TC4.1     | 0| || ||
| TC4.2     | 0 |  | |  | |
| Total     |||| 0/2||


### Kommentarer

Testen inom testsviten UC4 är ännu inte testbara då ingen funktionalitet för inloggning är tillgänglig.

| Test UC5  | a |STAT|datum|
| --------- |---|---|---|
| TC5.1     | -| FAIL|14/5|
| Total     || 0/1||


### Kommentarer

Applikationen har ännu inte en informativ startsida, testet passerar inte.

| Test UC6  | a |STAT|datum|
| --------- |---|---|---|
| TC6.1     | 0| ||
| Total     || 0/1||


### Kommentarer

Test inom testsviten UC6 är ännu inte testbart, applikationen är ännu inte deployed på en URL och är fortfarande i utvecklingsstadiet.