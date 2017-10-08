Django er i all hovedsak satt sammen av tre moduler, urls, views og models. Dette minner veldig mye om MVC modellen for strukturering av nettsider. 

Urls i django foretar ruting av linker og urls. Man kan se på urls i dajngo som en funksjon som tar inn en url, og sender en view basert på hvilken url den får inn. Dette gjøres ved hjelp av en regex.

Views i django er hvor det som skal vises på siden blir laget. Her blir informasjon fra databasen hentet inn som et queryset, og rendret sammen med en html side. I htmlen er det jinja logikk som sier hvordan dataen fra querysetet skal bli satt inn i htmlen. I views kan en også sjekke ut om en bruker er logget inn og logge inn brukere. 

Models er hvor en definerer databasestrukturen. I django bruker man en såkalt ORM(Object Relational Mapper) for å omgjøre models til faktiske databasespørringer og tabeller. Dette fører til at en kan skrive mer høynivå kode og en slipper også å lage mellomtabeller ved en mange til mange kobling, da ORMen ordner det for deg.

Settings filen i django lar deg gjøre mye. Her kan en blant annet sette krypteringsnøkkel, hvilken database som skal brukes, default url ved innlogging og mye mer. 

Admin filen i django brukes til å definere hva som skal vises i admin siden. Admin siden nås på `127.0.0.0.1:8000/admin` og lar deg modifisere og vise informasjon om databasen gjennom et GUI. Det at denne følger med gjør at en ikke må kunne programmere for å vedlikeholde og oppdatere en side som er laget med django.

