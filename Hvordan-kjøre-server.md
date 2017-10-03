For å kjøre server:

Sørg for å ha installert django og python 3.5

1. Åpne terminalen (Git bash for windows) i prosjektmappen
2. Naviger til `/mysite`   (bruk `cd <path>`, dvs. `cd mysite` fra prosjektmappen) <br>
Det vil si at du må finne lokaliseringen til `manage.py`.<br>
3. Hvis du ønsker å migrere en ny server skriv:<br>
`python3 manage.py migrate`
Hvis du oppdager at serveren ikke har *migratet* selv om du har gjort det tidligere kan du prøve:
`python3 manage.py migrate --run-syncdb`

4. Skriv `python3 manage.py runserver` eller `python manage.py runserver`

Hvis alt gikk bra kan du åpne følgende i nettsiden for å få opp nettsiden:

`127.0.0.1:8000`
`localhost:8000`

