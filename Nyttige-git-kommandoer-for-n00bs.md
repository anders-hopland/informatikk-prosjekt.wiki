# Kommandoer for git terminal<br><br>

`git status` <br>
Gir deg oversikt over hva som ligger på git vs. lokalt på pcen din. Hvilken branch du er på og generell status for branchen du er i. <br>**MERK!** Ikke mist kontrollen over hvilken branch du befinner deg i fordi det vil bare gi deg problemer senere. Både for mac og linux skal det finnes en liten kodesnutt som legger til branch i terminal prompten. For windows skal dette være innebygd i git bash.
<br><br>
`git add <file>` <br>
Hvis du har endret en fil eller filer på branchen din som du ønsker å legge til **git** så bruker du denne kommandoen. Punktum: "`.`", betyr alle filer som er endret. <br> **MERK!** vær forsiktig med å bruke denne da du i noen tilfeller legger til filer som ikke har noe med branchen din å gjøre. Javascript og backend hører ikke hjemme i en css branch feks.
<br><br>
`git reset --hard` <br>
Hvis du har lagt til filer eller endret på filer som du ikke ønsker å ta med i commiten likevel etter å skrevet `git add <file>` så kan du skrive `git reset`. Noen ganger har du ikke administrator rettigheter og må derfor *tvinge* en reset. Grunnen til dette er at du kan miste alle endringer som du har gjort på den branchen. I utgangspunktet vil bare git reset fjerne de lokale endringene fra git og ikke lokalt fra pcen. Deretter kan du bare bruke `git add <file>` til å legge til de filene du ville ha med på nytt.
<br><br>
`git commit -m <message title>` <br>
Git commit innebærer at du nå har endret noen filer (som er lagt til med `git add <file>`) og vil committe endringene. Tegnet "`-m`" betyr at du i samme slengen legger på en **tittel på maks 85 tegn** på commitmeldingen slik at når du ser commiten på github så kan du senere legge til en beskrivelse. Teksten skrives i mellom ``` "" ``` og skal i *presens* fortelle hva commiten i seg selv gjør, ikke hva du som person har gjort.
<br><br>
`git pull <remote> <branch>` <br>
En veldig viktig funksjon i git der du henter siste endringer fra `remote branch` til den branchen du er i. Etter at du har lagt til endringene og kjørt en commit, skal du **ALLTID** skrive denne kommandoen før `git push` for å sikre at du ikke overskriver andres endringer. Hvis du er i branch med navn `dev` og skal *pulle* fra `remote` branchen `dev` så kan du som en forkortelse skrive `git pull` i stedet for `git pull origin dev`. Ønsker du å hente siste endringer fra en annen branch som feks. `master` mens du er i `dev` branchen kan du skrive `git pull origin master`.<br> **Obs!** Ikke vær redd for at det da kan komme merge conflicts som du må løse.
<br><br>
`git push <remote> <branch>` <br>
**MERK!ALLTID** skriv `git pull <remote> <branch>` før du pusher.<br> 
På samme måte som `git pull` kan du mens du er i samme branch du skal pushe endringene til skrive `git push` som betyr det samme som `git push origin <navnet på branchen du er i>`. Du kan også pushe til andre brancher, men dette er ikke anbefalt. Da er det bedre at du kjører `git pull` fra den branchen du vil legge endringene i og deretter pusher den sammenlagte branchen du har opp til din egen på github. Deretter kan du gå inn på github og starte en pull request med master og din egen branch.
<br><br>
`git checkout <commit | branch | annet>` <br>
Git checkout bytter over til den branchen du skriver checkout til. `git checkout master` skifter over til masterbranchen. Da vil det ofte forekomme at du får forslag om å bruke `git stash` for å lagre endringene dine mens du sjekker ut en annen branch. Når du vil tilbake til branchen du jobber med kan du bruke checkout til å komme tilbake til forrige branchen du var i og skrive `git stash apply` for å legge tilbake de endringene du hadde lagret i mellomtiden. `git checkout` kan også brukes til å sjekke tidligere versjoner av en branch som for eksempel commits. Da skriver du `git log` for å hente loggen over commitmeldinger for den branchen du er i og deretter skriver `git checkout <commitkvitteringsnummer>`. 
<br><br>
`git stash` <br>
Lagrer alle endringer du har gjort på nåværende branch *midlertidig*.
<br><br>
`git stash apply` <br>
Henter endringene du lagret med `git stash` og setter dem inn i den branchen du er på.
<br><br>
