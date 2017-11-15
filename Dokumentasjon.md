# Dokumentasjon Green Week

## Oversikt
-  Helhetlig oversikt over programmet
-	Sette opp utviklingsmiljø
-	How-to på de mest avanserte delene
-	Oversikt over databasen

## Helhetlig oversikt
Programmet er skrevet i python3 med rammeverket django. Django er et gratis open source rammeverk skrevet i python. Django ble lansert i 2005 og med 12 års fartstid er det godt etablert med mye god dokumentasjon og et stort felleskap. 
Django baserer seg på MVC arkitekturen. Det består av en ORM(Object Relational Mapper) som fungerer som model. Django ORM fungerer som en mellommann mellom data modeller som du definerer i django og en relasjonsdatabase. Django views behandler http request og fungerer som et View. Django urls er Kontrolleren og knytter urls opp mot views som igjen returnerer en http request med en nettside. Django urls bruker regular expressions på å matche urls. 

Django inkluderer også mye ferdigskrevet funksjonalitet som gjør utviklingsjobben mye enklere. Dette inkluderer blant annet en webserver for utvikling og testing, et serialiseringssystem for å omgjøre data fra databasen til JSON eller XML, et admin interface  og et autentiseringssystem med kryptering. 

For å få mest mulig ut av dokumentasjonen forventes det at du har kjennskap til både python og django. Det forventes også kjennskap til html, css og flexbox til css. Det vil i hovedsak bli gått igjennom python kode da html-en og css-en for det meste er selvforklarende.

## Hvordan sette opp utviklingsmiljø
For å sette opp utviklingsmiljø starter en med å clone git repoet

Om du bruker ssh cloner du repoet ved å kopiere følgene inn i terminalen git@github.com:anders-hopland/informatikk-prosjekt.git
Om du bruker https cloner du repoet ved å kopiere følgene inn i terminalen https://github.com/anders-hopland/informatikk-prosjekt.git
For å sjekke at du har prosjektet kan du skrive ls i terminalen, og vil da se at det vil være en mappe informatikk-prosjektarbeid der

For kunne kjøre prosjektet lokalt på pcen trenger du python og django. I dette prosjektet bruker vi python 3. Om du lurer på om du har python 3 på maskiner skriver du python3 --version og vil da se om du har python, og isåfall hvilken versjon du har. Om du ikke har python 3 kan du laste det ned på følgende måte:

Om du er på en windows datamaskin får du tak python 3 ved å gå inn på følgende side og laste ned https://www.python.org/downloads/
Om du er på en maskin som kjører OSX kan du enten laste ned fra https://www.python.org/downloads/ eller laste ned via homebrew om du har dette installert på maskinen. Dette gjør du ved å skrive brew install python3 i terminalen din, så ordner homebrew resten
Om du er på en maskin som kjører linux skriver du apt-get install python3 i terminalen din, så ordner apt resten for deg
Etter at du har lastet ned python 3 må du laste ned django. Dette gjøres ved å skrive pip3 install django i terminalen. Pass på at du har django versjon 1.11 eller senere.

For å kjøre serveren og se at alt funker skriver du:

cd informatikk-prosjektarbeid/mysite
python3 manage.py makemigrations
python3 manage.py runserver
Deretter åpner du nettleseren din og går inn på http://127.0.0.1:8000/. Om du nå får opp noe vet du at alt funker.
Om du har make (unix kommando) kan du skrive:
```bash
cd informatikk-prosjektarbeid/mysite
make build
make runserver
```
For å hente inn eksempeldata må du ha make. Du kan du skrive:
```bash
make rebuild-db
```
Denne kommandoen henter inn eksempeldata fra users.json og skriver inn til databasen. Om kommandoen ikke fungerer, sjekk at du har filen users.json. Ved problemer, kontakt Anders Mølster Hopland.

Om du lurer på noe angående hvordan prosjektet er satt opp, sjekk ut prosjektets wiki sider, der ligger det mye oppdatert informasjon. 

## How to på de mest avanserte delene
Django består i hovedsak av tre moduler, views, urls og models. Nedenfor kommer en kjapp introduksjon til dette.

Django er i all hovedsak satt sammen av tre moduler, urls, views og models. Dette minner veldig mye om MVC modellen for strukturering av nettsider.

Urls i django foretar ruting av linker og urls. Man kan se på urls i dajngo som en funksjon som tar inn en url, og sender en view basert på hvilken url den får inn. Dette gjøres ved hjelp av en regex.

Views i django er hvor det som skal vises på siden blir laget. Her blir informasjon fra databasen hentet inn som et queryset, og rendret sammen med en html side. I htmlen er det jinja logikk som sier hvordan dataen fra querysetet skal bli satt inn i htmlen. I views kan en også sjekke ut om en bruker er logget inn og logge inn brukere.

Models er hvor en definerer databasestrukturen. I django bruker man en såkalt ORM(Object Relational Mapper) for å omgjøre models til faktiske databasespørringer og tabeller. Dette fører til at en kan skrive mer høynivå kode og en slipper også å lage mellomtabeller ved en mange til mange kobling, da ORMen ordner det for deg.

Settings filen i django lar deg gjøre mye. Her kan en blant annet sette krypteringsnøkkel, hvilken database som skal brukes, default url ved innlogging og mye mer.

Admin filen i django brukes til å definere hva som skal vises i admin siden. Admin siden nås på 127.0.0.0.1:8000/admin og lar deg modifisere og vise informasjon om databasen gjennom et GUI. Det at denne følger med gjør at en ikke må kunne programmere for å vedlikeholde og oppdatere en side som er laget med django.

**Generell info om Django Models**
I Django models har en flere ulike datatyper, for eksempel vil `models.CharField(max_length=255)` være ekvivalent med SQls `VARCHAR(255)`. I django har du også flere attributter du kan endre for å forandre hvordan modellene blir presentert i admin siden. Nedenfor kommer det generell informasjon om django models, for mer spesifikk dokumentasjon, sjekk ut informasjon om databasen seksjonen.

```python
class Person(models.Model):
    name = models.CharField(max_length=255)
    age = models.IntegerField()
```
Koden over vil lage en en tabell med feltene name og person som henholdsvis blir representert som en tekststreng av variabel lengde og et heltall. Det ekvivalente i SQL ville ha vært:
```SQL
    CREATE TABLE Person(
    name VARCHAR(255),
    age INT
);
```

```python
def __str__(self):
    return self.user.username
```
Denne koden vil eksempelvis bestemme hva en attributt av denne klassen vil hete i django admin siden.
```python
class Meta:
    verbose_name = 'Extend user'
    verbose_name_plural = 'Extend users'
```
I metaklassen til en modell bestemmer du det som ikke er en del av attributtene til modellen. Her kan eksempelvis sortering bli bestemt. `verbose_name` og `verbose_name_plural` bestemmer entalls og flertallsformen modellen skal skrives på i admin siden

**Django views**
I Django views kan en velge om en vil skrive klassebaserte views eller funksjonsbaserte views. I dette prosjektet har det blitt brukt funksjonsbaserte views. I funksjonsbaserte views blir hvert view skrevet som en funksjon, uten mulighet for arv. Et funksjonsbasert view må alltid ta inn request som første parameter, men kan også ta inn flere parametre. 
```python
from django.http import HttpResponse
import datetime

def return_dato(request):
   dato = datetime.datetime.now
   html = '<html><head><title>Dato</title></head><body><p>Datoen er: 'dato'</p></body></html>'
   return HttpResponse(html)
```
Her blir det returnert et simpel html side med dagens dato på. Viewsene i dette programmet er større og mer komplekse enn som så. Under vises et eksempel av godkjenn tilbud manager sitt view.
```python
def godkjenn_tilbud_manager(request, tilbud_id):
    user = request.user
    if not request.user.is_authenticated():
        return render(request, 'registration/login.html', {})

    rolle = user.profile.role
    if rolle == 'manager':

        tilbud = Tilbud.objects.get(id=tilbud_id)
        form = GodkjennTilbudManagerForm(instance=tilbud)

        if request.method == 'POST':
            form = GodkjennTilbudManagerForm(request.POST, instance=tilbud)
            if form.is_valid():
                form.save()
                cd = form.cleaned_data
                #Accepted offer
                if cd['godkjent_av_manager'] == True:
                    Consert.objects.create(artist=tilbud.artist,
                                           tidspunkt=tilbud.tidspunkt,
                                           sceneNavn=tilbud.scene_navn,
                                           inntekter=tilbud.pris)

                return redirect('tilbud_liste_manager')

        return render(request, 'app/godkjenn_tilbud_manager.html', {'tilbud': tilbud,
                                                                    'form': form,
                                                                    'rolle': rolle
                                                                    })
    else:
        return redirect('dashboard')
```

For å gå igjennom denne komplekse funksjonen steg for steg så startes det med å hente ut innlogget bruker. Om bruker ikke er innlogget, redirect til loginside
```python
user = request.user
if not request.user.is_authenticated():
    return render(request, 'registration/login.html', {})
```
Deretter blir det sjekket at brukeren har riktig, rolle, dvs at brukeren har lov til å se hva som er på siden. Hvis ikke, redirect til dashbord
```python
user = request.user
rolle = user.profile.role
if rolle == 'manager':
    ...
else:
    return redirect('dashboard')
```

Etter at det har blitt fastslått at brukeren er logget inn og har de riktige tillatelsene, begynner vi å lage en respons. I dette tilfellet har vi fått inn tilbud_id som et argument, og kan med dette hente ut dette tilbudet fra databasen og lage en form av det.
```python
tilbud = Tilbud.objects.get(id=tilbud_id)
form = GodkjennTilbudManagerForm(instance=tilbud)
```
Etter dette venter vi på respons fra brukeren fra fomren, det vil da komme en `POST request`. Dette sjekkes ved:
```python
if request.method == 'POST':
    ...
```
Når vi har mottatt en `POST request` må vi behandle den. I dette tilfellet med en form henter vi først ut data fra formen og sjekker at den er gyldig, hvis ikke returnerer vi siden uten å bry oss om formen. Her har django noen ferdigbygde metoder for oss siden vi bruker django forms
```python
form = GodkjennTilbudManagerForm(request.POST, instance=tilbud)
if form.is_valid():
    ...
    return ...
return render(request, 'app/godkjenn_tilbud_manager.html', {'tilbud': tilbud,
                                                            'form': form,
                                                            'rolle': rolle
                                                            })
```
Nå som vi har fastslått at formen er gyldig, lagrer vi formen og henter ut dataen. Deretter bruker vi denne dataen til å lage en ny instans av konsert tabellen i databasen.
```python
form.save()
cd = form.cleaned_data
#Accepted offer
if cd['godkjent_av_manager'] == True:
    Consert.objects.create(artist=tilbud.artist,
                      tidspunkt=tilbud.tidspunkt,
                      sceneNavn=tilbud.scene_navn,
                      inntekter=tilbud.pris)
```
Til slutt må vi redirecte til en ny side, i og med at brukeren nå har sendt inn svar på formen
```python
return redirect('tilbud_liste_manager')
```

**Django urls**
Django urls er styreenheten i Django, og ruter urls til funksjoner. For å gjøre dette brukes regex for å matche urls. Et enkelt eksempel på dette er:
```python
url(r'^dashboard/$',
    dashboard,
    name='dashboard'),
```
Her blir alt som begynner på dashboard og slutter på hva som helst etter `/` matchet på. Et mer avansert eksempel er:
```python
url(r'^legg_til_behov_manager/(?P<artist>\w+)/(?P<concert_id>\d+)/$',
    legg_til_behov_manager,
    name='legg_til_behov_manager'),
```
Her vil `/(?P<artist>\w+)/` matche en hvilken som helst streng med ord mellom to skråstreker. Dette resultatet vil bli lagret i variabelen `artist` og bli sendt med videre til `legg_til_behov_manager` viewet 

## Oversikt over databasen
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

**Extend user**
Extend user er en utvidelse av django sin innebygde User klasse for autentisering. Denne er laget for å kunne gi hver bruker en rolle.
```python
class Extend_user(models.Model):
    user = models.OneToOneField(User, on_delete=models.CASCADE, related_name='profile')
    role = models.CharField(max_length=250, choices=STATUS_CHOICES)

    def __str__(self):
        return self.user.username

    class Meta:
        verbose_name = 'Extend user'
        verbose_name_plural = 'Extend users'
```

**Rigging**
Rigging er en amnge til mange relasjon mellom tilbud og konsert, som også inneholder tidspunktet som riggingen foregår på.
```python
class Rigging(models.Model):
    person = models.ManyToManyField(User)
    #Tidspunkt for når person skal være med på å rigge
    tidspunkt_for_konsert = models.CharField(max_length=100)
    tidspunkt_etter_konsert = models.CharField(max_length=100)

    def __str__(self):
        return "rigging"

    class Meta:
        verbose_name = 'Rigging'
        verbose_name_plural = 'Riggings'
```

**Behov**
Behov er alle de behov som et band måtte ha. Choices er de forskjellige behovstypene et band kan ha, og inneholder instrumenter, lyd, lys og andre.
```python
class Behov(models.Model):
    type = models.CharField(max_length=250, choices=NEED_CHOICES)
    behov = models.CharField(max_length=250)

    def __str__(self):
        return self.behov
```

**Artist**
Artist er en tabell som lagrer info om en gitt artist. Artist må ha et unikt navn. `slug` er hvilken url som skal vises for artisten, og blir autogenerert etter en ny modell instans blir laget. Vi ser at save metoden blir overstyrt og kaller på create_slug som lager en slug ved å bytte om mellomrom med bindestreker i artistnavnet, før save blir kalt på.
```python
class Artist(models.Model):
    navn = models.CharField(max_length=250, unique=True)
    sjanger = models.CharField(max_length=250)
    manager = models.ManyToManyField(Extend_user)
    slug = models.SlugField(max_length=50, blank=True, unique=True)

    def __str__(self):
        return self.navn

    def create_slug(self):
        self.slug = self.navn.replace(' ','_')

    def save(self, *args, **kwargs):
        self.create_slug()
        super().save()

    class Meta:
        verbose_name = 'Artist'
        verbose_name_plural = 'Artister'
```

**Consert**
Consert lagrer info om en konsert. Mange av attributtene kan være blank som følge av at en instans av konsert skal kunne lages fra dataene fra en tilbud instans. De andre attributtene vil bli satt eller generert på et senere tidspunkt. `consert_url` og `band_detaljer` returnerer en url som kan brukes på siden, og fungerer ved å dynamisk konkatinere flere attributter sammen til en felles url. 
```python
class Concert(models.Model):
    artist = models.ForeignKey(Artist, related_name='concert')
    behov = models.ManyToManyField(Behov, blank=True)
    tidspunkt = models.DateField()
    sceneNavn = models.CharField(max_length=250, choices=SCENER)
    rigging = models.ManyToManyField(Rigging, blank=True)
    tilskuertall = models.IntegerField(default=0, blank=True)
    inntekter = models.IntegerField(default=0, blank=True)
    nokkelInfo = models.TextField(blank=True)
    kostnader = models.IntegerField(default=0, blank=True)
    billettpris = models.IntegerField(editable=False, null=True)

    def __str__(self):
        return self.artist.navn

    def consert_url(self):
        return reverse('konsert', args=[self.tidspunkt.year, self.tidspunkt.strftime('%m'),
                                        self.tidspunkt.strftime('%d'), self.id])

    def band_detaljer_url(self):
        return reverse('band_detaljer', args=[self.id])

    class Meta:
        verbose_name = 'consert'
        verbose_name_plural = 'conserts'
        unique_together = ('tidspunkt', 'sceneNavn')
```

**Tilbud**
Et tilbud blir laget av bookingansvarlig, og skal være mulig å omgjøre til en konsert. Choices scener er de ulike scenene som et band kan spille på. Disse er Storsalen, Hallen og storhallen. `godkjent_av_bookingsjef`, `sendt_av_ansvarlig` og `godkjent_av_manager` er None by default, noe som `NullBooleanField` tillater. Disse vil bli satt etter hvert som de respektive personene velger om de vil godkjenne eller ikke, og fungerer dermed som et mailsystem.
```python
class Tilbud(models.Model):
    artist = models.ForeignKey(Artist)
    soknad = models.TextField()
    pris = models.IntegerField()
    tidspunkt = models.DateField()
    scene_navn = models.CharField(max_length=250, choices=SCENER)
    godkjent_av_bookingsjef = models.NullBooleanField(blank=True, null=True, default=None)
    sendt_av_ansvarlig = models.NullBooleanField(blank=True, null=True, default=None)
    godkjent_av_manager = models.NullBooleanField(blank=True, null=True, default=None)

    def __str__(self):
        return 'tilbud til ' + str(self.artist.navn)

    class Meta:
        verbose_name = 'tilbud'
        verbose_name_plural = 'tilbud'
```

**Band**
Band inneholder nøkkelinfo om et band. All info er lagret som tekst, da det skal være mulig å legge ved mer info, som for eksempel at albumsalg var "100.000 plater, men usikkerhet rundt dette".
```python
class Band_Info(models.Model):
    band = models.CharField(max_length=250)
    nokkelInfo = models.TextField()
    stromtjeneste = models.TextField()
    albumSalg = models.TextField()
    norskeKonserter = models.TextField()

    def __str__(self):
        return self.band

    class Meta:
        verbose_name = 'Band Info'
        verbose_name_plural = 'Band Information'
```



