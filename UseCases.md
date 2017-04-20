#  Register User

## Akteure
*  NewUser
*  "Service" Authentication
## Auslöser
* NewUser möchte sich Regestrieren
## Ergebnisse
* NewUser => RegistredUser oder Abgelehnt
## Ablaufbeschreibung
1. NewUser möchte sich Registrieren
2. NewUser fühlt Formular aus
3. NewUser bestätigt Formular 
4. System überträgt Formular Daten an Authentication
5. NewUser u. Programm Warten auf antwort von Authentication
6. Authentication antwortet mit true = OK oder false = Not OK
7. Bei true werden dem NewUser die neuen Zugangsdaten übergeben und er wird nun zum RegistredUser
8. Bei false wird der NewUser über seine ablehnung Informiert

## Ausnahmen/Fehler
* Formular nicht korrekt ausgefühlt = Ablehnung
* Authentication nicht erreichbar

## Offene Fragen 
Wie soll bei nicht erreichen von Authentication gehandelt werden
1. Warten und nochmal probieren
2. Meldung zum NewUser übermitteln mit nachrich das dieser es später nochmal versuchen soll
3. Garnichts


