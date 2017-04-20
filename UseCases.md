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
4. Formular Daten werden an Authentication gegeben
5. NewUser u. Programm Warten auf antwort von Authentication
6. Authentication antwortet mit true = OK oder false = Not OK
7. Bei true werden dem NewUser die neuen Zugangsdaten übergeben und er wird nun zum RegistredUser
8. Bei false wird der NewUser über seine ablehnung Informiert
9. Programm wartet auf nächste Interaktion
## Ausnahmen
