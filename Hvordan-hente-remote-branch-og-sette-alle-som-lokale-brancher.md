Først og fremst kom deg til repository-mappen først.
<br><br>
**For sikkerhetsskyld skriv:** <br>
`git fetch` (denne skal hente de fleste), hvis ikke: `git fetch --all`
<br><br>
Skriv `git branch` for å få en oversikt over **lokale** brancher<br>
Skriv `git branch --all` for å få en oversikt over både **lokale** og **remote** brancher.
<br> <br>
Det som skjer er at du henter alle brancher fra `remote` (fra github) slik at du har dem i din **git** på pcen.
Det du nå ønsker å gjøre er å lage lokale brancher til disse i git og koble de opp mot dem som er på github slik at du kan jobbe med dem.
<br><br>
*Kopier denne og lim inn*     (Ctrl + insert for å lime inn i terminal) <br>
```for remote in `git branch -r `; do git branch --track $remote; done``` <br> <br>

Hvis du nå skriver `git branch` så skal du få opp alle de **lokale** branchene.

