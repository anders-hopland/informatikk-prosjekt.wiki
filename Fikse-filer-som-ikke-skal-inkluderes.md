Hvis det forekommer filer som er `modified, deleted, added` når dere kjører `git status` som dere ønsker å fjerne kan dere gjøre slik:

Hvis dere har en fil som feks. `db.sqlite3` eller `.idea` osv. så bør dere fjerne disse fra **git-en** deres.
<br><br>
Kommando for å fjerne en fil fra **GIT** (altså ikke github eller lokale endringer).<br>
`git rm -f (-r) <fil>`<br><br>

`rm` betyr slett.<br>
`-f` er et *flagg* der du *forcer* en slett<br>
`-r` brukes dersom <fil> er en mappe for å inkludere alle filene i mappen også (.idea feks)<br>
Her vil vi ikke trenge `-r` for `db.sqlite3` feks.
`<fil>` vil være filnavn/mappenavn som `db.sqlite3` eller `.idea`