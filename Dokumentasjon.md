# Dokumentasjon Green Week

# Oversikt
-  Helhetlig oversikt over programmet
-	Sette opp utviklingsmiljø
-	How-to på de mest avanserte delene
-	Oversikt over databasen

# Helhetlig oversikt
Programmet er skrevet i python3 med rammeverket django. Django er et gratis open source rammeverk skrevet i python. Django ble lansert i 2005 og med 12 års fartstid er det godt etablert med mye god dokumentasjon og et stort felleskap. 
Django baserer seg på MVC arkitekturen. Det består av en ORM(Object Relational Mapper) som fungerer som model. Django ORM fungerer som en mellommann mellom data modeller som du definerer i django og en relasjonsdatabase. Django views behandler http request og fungerer som et View. Django urls er Kontrolleren og knytter urls opp mot views som igjen returnerer en http request med en nettside. Django urls bruker regular expressions på å matche urls. 

Django inkluderer også mye ferdigskrevet funksjonalitet som gjør utviklingsjobben mye enklere. Dette inkluderer blant annet en webserver for utvikling og testing, et serialiseringssystem for å omgjøre data fra databasen til JSON eller XML, et admin interface  og et autentiseringssystem med kryptering. 

For å få mest mulig ut av dokumentasjonen forventes det at du har kjennskap til både python og django. Det forventes også kjennskap til html, css og flexbox til css. Det vil i hovedsak bli gått igjennom python kode da html-en og css-en for det meste er selvforklarende.

# Hvordan sette opp utviklingsmiljø
For å sette opp utviklingsmiljø starter en med å clone git repoet
- Om du bruker ssh cloner du repoet ved å kopiere følgene inn i terminalen 
```shell
git clone git@github.com:anders-hopland/informatikk-prosjekt.git
```
- Om du bruker https cloner du repoet ved å kopiere følgene inn i terminalen 
```shell 
git clone https://github.com/anders-hopland/informatikk-prosjekt.git
```

For å sjekke at du har prosjektet kan du skrive `ls` i terminalen, og vil da se at det vil være en mappe `informatikk-prosjektarbeid` der

For kunne kjøre prosjektet lokalt på pcen trenger du python og django. I dette prosjektet bruker vi python 3. 
Om du lurer på om du har python 3 på maskiner skriver du `python3 --version` og vil da se om du har python, og isåfall hvilken versjon du har. Om du ikke har python 3 kan du laste det ned på følgende måte:
-  Om du er på en windows datamaskin får du tak python 3 ved å gå inn på følgende side og laste ned https://www.python.org/downloads/
-  Om du er på en maskin som kjører OSX kan du enten laste ned fra https://www.python.org/downloads/ eller laste ned via homebrew om du har dette installert på maskinen. Dette gjør du ved å skrive `brew install python3` i terminalen din, så ordner homebrew resten
-  Om du er på en maskin som kjører linux skriver du `apt-get install python3` i terminalen din, så ordner apt resten for deg

Etter at du har lastet ned python 3 må du laste ned django. Dette gjøres ved å skrive `pip3 install django` i terminalen. Pass på at du har django versjon 1.11 eller senere.

For å kjøre serveren og se at alt funker skriver du: 
-   `cd informatikk-prosjektarbeid/mysite`
-   `python3 manage.py runserver`
- Deretter åpner du nettleseren din og går inn på `http://127.0.0.1:8000/`. Om du nå får opp noe vet du at alt funker.

Om du lurer på noe angående hvordan prosjektet er satt opp, sjekk ut prosjektets wiki sider, der ligger det mye oppdatert informasjon. 

#Oversikt over databasen
SqLite3 brukes som database. SqLite3 er en fullstendig SQL database. SqLite3 trenger ikke en egen server prosess. Den leser istedenfor til og fra binære filer direkte på disk. SqLite er cross plattform og samme fil fungerer både på 32 bits og 64 bits systemer. For å utføre spørringer mot databasen brukes Django ORM(Object Relational Mapper) som omgjør NoSQL spørringer til SQL. Dette gjør det lett å lage kompliserte spørringer, og du slipper å tenke på mellomtabeller i mange til mange forhold da django RM tar hånd om det for deg.
Databasen består av følgende tabeller. Mellomtabeller i mange til mange forhold er ikke tatt med da de blir definert av django når databasen bygges. 

 - Extend User
 - Rigging
 - Behov
 - Artist
 - Consert
 - Tilbud
 - Band

Under ligger det et bilde av et ER diagram av databasen. Tabeller som ikke er nevnt over er laget av Django, og du som utvikler trenger ikke å tenke på dem da Django tar hånd om alt relatert til de. 

![](https://i.imgur.com/CjwiN96.png)
