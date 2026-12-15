# De Bron BaO – Budingen — schoolsite

Statische site (zeven pagina's, geen build-stap, geen externe requests) voor **De Bron BaO – Budingen**,
een school van Aura Scholen. Kleuter- en lager onderwijs, Linterseweg 10, 3440 Budingen (Zoutleeuw).
De map kan als geheel op shared hosting worden gezet.

## inschrijven.html: cirkel achter de foto weg, affiche-blok erbij, knop naar nieuw aanmelddomein (14-12-2026, Johan)

- `.page-head--foto::after{display:none}` in `school.css`: de decoratieve radiale cirkel van `.page-head`
  kwam achter de foto te liggen als een licht wazig cirkelsegment. Op paginakoppen met foto staat ze
  nu uit (raakt zowel `schoolvisie.html` als `inschrijven.html`). `?v=` naar `20261214f`.
- **Affiche-blok overgenomen van De Wijsneus:** `assets/docs/affiche-aanmelden-bao-tienen-2027-2028.pdf`
  (4,6 MB) en `assets/img/affiche-aanmelden-bao-tienen-tegel.webp` (105 kB) zijn gekopieerd, samen met
  de `.affiche`-regels uit de `school.css` van De Wijsneus. Op `inschrijven.html` staat nu een split
  "De affiche van het LOP Tienen" met de affiche-tegel (PDF-badge + "Open de affiche") tussen het blok
  "Aanmelden in Zoutleeuw" en de twee kaarten ("Wat neem je mee?", "Lopend schooljaar").
- **Knop 'Naar het aanmeldsysteem'** wijst nu naar `https://www.naarschoolindebuurt.be/aanmelden`
  (Johan schreef `naarschoolineebuurt.be`, maar dat domein bestaat niet; de echte site is
  `naarschoolindebuurt.be` — regio Tienen, Hoegaarden, Landen en Zoutleeuw). De twee tekstlinks in de
  stappen en de kaart "Meer informatie" verwijzen nog naar `naarschoolinvlaanderen.be`.

## inschrijven.html herzien; 'Inschrijven' uit het menu (14-12-2026, Johan)

- **Menu:** het item "Inschrijven" tussen Praktisch en Documenten is uit de horizontale menubalk
  gehaald op alle pagina's. De oranje CTA-knop "Inschrijven" rechts blijft. Op `inschrijven.html`
  zelf wijst die knop nu naar `inschrijven.html` met `aria-current="page"` (voordien `contact.html`),
  zodat het menu daar zijn actieve item niet verliest. In de footer-kolom "Navigatie" blijft
  "Inschrijven" gewoon staan.
- **Sectie 'Capaciteit'** ("Hoeveel plaatsen zijn er?") is verwijderd; de meta description vermeldt
  "het aantal plaatsen" niet meer.
- **Sectie 'Hoe schrijf je in?'** is vervangen door de sectie "Schooljaar 2027-2028 / Aanmelden en
  inschrijven" van De Wijsneus (Oplinter): vier stappen (01 Aanmelden 23 februari – 16 maart 2027,
  02 Resultaat 16 april 2027, 03 Inschrijven op school 27 april – 18 mei 2027, 04 Vrije
  inschrijvingen vanaf 25 mei 2027), de kaarten "Wat neem je mee?" en "Lopend schooljaar", en de knop
  "Naar het aanmeldsysteem".
- In de plaats van "De affiche van het LOP Tienen" staat nu een blok **"Aanmelden in Zoutleeuw"**
  (de tekst die eerst in de aparte sectie 'Aanmelden in Zoutleeuw' stond: digitaal aanmeldingssysteem,
  vrij inschrijven na de aanmeldperiode, voorrang voor broers/zussen en personeelskinderen) met
  daarnaast de kaart "Meer informatie" (link naar naarschoolinvlaanderen.be). Die aparte sectie is
  daarna opgeheven — de inhoud staat nu in het nieuwe blok.
- **Foto in de paginakop:** `De Bron 063.jpg` (2835×1890) is omgezet naar
  `assets/img/inschrijven-063.webp` (720×480, 50 kB) en staat rechts naast "Inschrijven" in de
  paginakop (`page-head--foto`, zoals op `schoolvisie.html`), met alt-tekst over het winkeltje spelen.

## praktisch.html: anti-pestbeleid-blokje weg, foto in de paginakop (14-12-2026, Johan)

- In de sectie **Afspraken en leefregels** is het documentblok met de link naar
  `assets/docs/anti-pestbeleid.pdf` ("Anti-pestbeleid (welzijnsbeleid)") verwijderd. De kaart "Meer
  afspraken" staat nu alleen in de sectie (max-width 46rem, de `.split` is weg omdat de tweede kolom
  leeg werd). De pdf zelf blijft staan en blijft gelinkt vanop `documenten.html`; de lead-tekst van
  de sectie noemt "een anti-pestbeleid" nog steeds.
- **Foto bij de schooldag:** `De Bron 141.jpg` (2835×2073) is omgezet naar
  `assets/img/praktisch-141.webp` (720×526, 38 kB). Eerst stond ze in de paginakop
  (`page-head--foto`), maar op 14-12-2026 vroeg Johan ze te verhuizen naar de sectie Schooluren:
  ze staat nu onderaan "Hoe ziet een schooldag eruit?" (na het tijdschema en de noot, in een
  `figure.foto` van max. 640 px, `loading="lazy"`) en de paginakop is terug gewoon. Daarvoor is
  `.page-head__foto` in `school.css` wel losser gemaakt (geen vaste `aspect-ratio` meer, `img` op
  `width:100%; height:auto`) zodat de kop op `schoolvisie.html` met elke verhouding werkt.
  `?v=` naar `20261214e`.

## Eigen sectie voor de drie kaders Straal. Leer. Leef. (14-12-2026, Johan)

De drie kaders stonden eerst onder de vier kaarten in de sectie 'Pijlers'. Ze hebben nu een eigen
sectie gekregen, direct na 'Pijlers' (met de twee foto's) en vóór de CTA:
`section section--warm section--torn` met id `straal-leer-leef`, eyebrow "Straal. Leer. Leef.", titel
"Drie woorden, één school" en lead "Zo staat het in ons logo. En zo proberen we elke dag te werken."
— de kop die vroeger op de startpagina boven deze drie kaders stond.

## schoolvisie.html: pedagogisch project weg, 'Projecten' werd 'Pijlers', oude Straal-Leer-Leef-kaders erbij (14-12-2026, Johan)

- De sectie **Pedagogisch project** ("Een katholieke school in de christelijke traditie") is
  verwijderd. De CTA onderaan ("Het volledige pedagogisch project lezen?") bleef staan — die verwijst
  naar het document en naar de pagina Documenten.
- De sectie heet nu **Pijlers** (was Projecten): eyebrow "Pijlers", titel "Vier pijlers waar je het
  aan merkt", lead "Onze visie blijft niet op papier. Dit zijn de pijlers waaraan je ze elk
  schooljaar merkt." Het anker werd `#pijlers` (was `#projecten`, nergens gelinkt). De page-head-lead
  zegt nu ook "welke pijlers dat tot leven brengen". De sectie kreeg `section--wit` (de witte sectie
  ervoor is weg; de page-head is warm).
- De **drie oude kaders 'Straal / Leer / Leef'** van de startpagina staan nu in deze sectie, onder de
  vier kaarten: 01 — Straal "Je kind mag gezien worden", 02 — Leer "Degelijk onderwijs, ook buiten de
  klas", 03 — Leef "Gezond, milieubewust en veilig", met de oorspronkelijke teksten en iconen.
  Let op: de tekst van 01 noemt nog de schoolraad als overlegorgaan (de sectie Schoolraad op
  `onze-school.html` is weg, het orgaan zelf bestaat nog).
- **Foto rechts in de paginakop:** `De Bron 013.jpg` (2499×2835) is omgezet naar
  `assets/img/klaslokaal-013.webp` (720×817, 48 kB, q80) en staat in de paginakop van
  `schoolvisie.html` rechts naast het kruimelpad, de titel "Schoolvisie" en de inleiding. Daarvoor
  kreeg de sectie de klasse `page-head--foto`; in `school.css` staan de twee kolommen
  (`minmax(0,1fr) minmax(0,340px)`), het kader met de eigen verhouding 720/817 en onder 860 px één
  kolom met de foto onder de tekst. Het `?v=`-token ging naar `20261214d`.

## Team: Heidi Onkelinx uit '5 jaar', e-mailadres enkel bij directie, secretariaat en zorgcoördinator (14-12-2026, Johan)

- Heidi Onkelinx is uit de kaart "5 jaar" gehaald; ze staat enkel nog bij "2,5 en 3 jaar". Daarmee
  is het openstaande punt uit de vorige nota afgesloten.
- De 12 leerkrachtkaarten tonen enkel nog namen: alle `mailto:`-links en adresregels zijn eruit.
  Alleen **Directie**, **Secretariaat** en **Zorgcoördinator** houden hun e-mailadres.
- De inleidende zin "De e-mailadressen volgen het patroon voornaam.naam@aurascholen.be" is daarmee
  overbodig geworden en verwijderd; de sectiekop bestaat nu uit eyebrow + titel.
- Op de rest van de site komen geen andere leerkrachtadressen voor (gecontroleerd met grep over
  alle pagina's).
- Daarna (zelfde dag) het label "Zorg en co-teaching 4–6" vervangen door
  "Zorg en co-teaching 3 – 4 – 5 – 6".
- Ook de regel "Nathalie Schoovaerts, anker lagere school" uit het CLB-blok ("Medewerkers voor
  onze school") is geschrapt; de drie andere namen blijven.

## Team aangepast (14-12-2026, Johan)

Vijf naamswijzigingen in het teamraster van `onze-school.html`:

| klas/rol | was | werd |
|---|---|---|
| Zorgcoördinator | Chantal Jacobs | Katrijn Coosemans |
| 2,5 en 3 jaar | An Van Overveldt | Heidi Onkelinx |
| 2de leerjaar (co-teacher) | Kirsten Swillen | Anja Brans |
| 6de leerjaar | Charlotte Van Gossum | Brecht Ruyters |
| Bewegingsopvoeding (kleuters) | Kirsten Swillen | Stephanie Moureau |

- De nieuwe e-mailadressen volgen het patroon dat de pagina zelf noemt
  (`voornaam.naam@aurascholen.be`): `katrijn.coosemans@`, `brecht.ruyters@`. Heidi Onkelinx en Anja
  Brans hadden al een adres (zelfde link hergebruikt). Stephanie Moureau staat er zonder mailto, net
  zoals Kirsten Swillen op die regel stond.
- Volgens de beslissing van 27-10-2026 is de vermelding "Samenstelling volgens de schoolbrochure
  2025-2026" uit de inleiding gehaald zodra de school de nieuwe namen doorgeeft; de zin over het
  e-mailpatroon blijft staan.
- **Openstaand:** Heidi Onkelinx staat nu in twee kaarten (2,5 en 3 jaar én 5 jaar) en Anja Brans in
  drie (1ste, 2de en 3de leerjaar, telkens als co-teacher). Nagevraagd bij Johan of Heidi uit "5 jaar"
  moet.

## Schoolraad weg; website van Aura Scholen in het zetel-blok (14-12-2026, Johan)

- De sectie **Schoolraad** op `onze-school.html` (id `schoolraad`, "Ouders, personeel en lokale
  gemeenschap" met de ledenlijst) is volledig verwijderd, ook uit de meta-description. Er linkte
  niets naar het anker. Omdat de secties daarna twee witte blokken na elkaar hadden, is het
  kleurritme hersteld: Oudercomité kreeg `section--warm section--torn`, CLB werd `section--wit`
  (volgorde nu: verhaal wit — team warm — schoolbestuur wit — oudercomité warm — CLB wit — CTA oranje).
- **`aurascholen.be`** staat nu onder het telefoonnummer in elk blok "Maatschappelijke zetel"
  (Aura Scholen vzw): op `onze-school.html` (kaart), `contact.html` (blok Schoolbestuur) en in de
  footer-seat "Schoolbestuur" van `index.html`, telkens als `<a href="https://aurascholen.be"
  rel="noopener">`. `seo.py` bleef daarna op 0 artefacten.

## Foto 'De Bron 151 kopie' niet meer bijgesneden (14-12-2026, Johan)

`schilderen-meisje.webp` was een 4:3-uitsnede; die was wel nodig om de fotoband gelijk te houden. Nu
staat de volledige foto erop: `De Bron 151 kopie.jpg` (1329×1661) is ongewijzigd verkleind naar
1000×1250 (128 kB, webp q80) en het `width`/`height`-attribuut is 1000×1250.

Om dat zonder snijden te kunnen tonen kreeg de band op `onze-school.html` de klasse
`fotoband--staand` (de inline `grid-template-columns` is weg). In `school.css`:

- kolommen `minmax(0,1.667fr) minmax(0,1fr)` — de verhouding tussen de liggende gymfoto (4:3) en de
  staande foto (4:5), zodat beide even hoog uitkomen (1440 px: 731×548 naast 439×548);
- de eerste foto `height:auto; aspect-ratio:4/3`, de tweede `height:auto; aspect-ratio:auto;
  object-fit:contain` — geen `height:100%` meer, dat rekte het kader op tot de rijhoogte;
- onder 760 px: één kolom, de staande foto op ware verhouding.

Let op: de kruin van het meisje raakt in het origineel al de bovenrand; dat is dus geen uitsnede van
de site.

## Cache-busting `?v=` op CSS en JS (14-12-2026)

Johan zag de vergrote foto niet: hij bekijkt de site via het portaal (`:8088`, een kale
`python -m http.server`) en Chrome hield `school.css` uit cache. Daarom dragen alle pagina's nu
`assets/css/aura-base.css?v=20261214b`, `assets/css/school.css?v=20261214b` en
`assets/js/aura.js?v=20261214b`; dezelfde pass liep over de hele vloot (117 pagina's, 17 sites) en
alle zips zijn opnieuw gebouwd. Zo'n query moet bij elke latere CSS- of JS-wijziging opgehoogd worden.

## Foto bij het verhaal vult de kolom; twee foto's in de fotoband vervangen (14-12-2026, Johan)

- **Schoolfoto groter.** Op de printscreen tekende Johan een kader van 512×370 (gemeten in de
  schermafbeelding; de foto was daar nog 340×223, dus een gecachte school.css). `.foto--klein` staat
  nu op `max-width:100%; aspect-ratio:4/3; justify-self:stretch`, zodat de foto de volledige
  rechterkolom van `.split` vult: 582×437 op 1440 px, in balans met de teksthoogte.
- **Fotoband.** Twee van de twee foto's onder het verhaal zijn vervangen:
  `begeleiding-juf.webp` ("Samen aan de werkboeken") → `gymles-uitleg.webp` uit `De Bron 168.jpg`
  (turnleerkracht voor een rij leerlingen in de gymzaal, bijschrift "Uitleg in de gymzaal");
  `schilderen-kleuter.webp` ("Schilderen in de kleuterklas") → `schilderen-meisje.webp` uit
  `De Bron 151 kopie.jpg` (4:3-uitsnede met hoofd en verfpotjes in beeld, bijschrift "Schilderen aan
  de knutseltafel"). Beide omgezet naar webp (q80, 1000 px breed, 77 en 80 kB), met nieuwe
  alt-teksten. De twee oude bestanden zijn uit `assets/img/` verwijderd.

## Foto bij het verhaal vergroot (14-12-2026, Johan)

`.foto--klein` in `assets/css/school.css` stond op `max-width:340px; aspect-ratio:340/223` — de maat
van de oude 340 px-foto. De nieuwe foto (`debron-buiten.webp`, 640×480) mag nu de halve kolom vullen:
`max-width:min(100%,560px); aspect-ratio:4/3; justify-self:end`. Op 1440 px is de foto 560×420, op
mobiel neemt ze de volle breedte van de kolom met de gewone marges. 560 px is de bovengrens omdat de
bron 640 px breed is.

## Schoolgebouw-foto op `onze-school.html` vervangen (14-12-2026, Johan)

De kleine foto bij het verhaal ("Het schoolgebouw aan de Linterseweg") was `HetgebouwDEBRON.jpg`
(340×223). Ze is vervangen door `debron-buiten.webp` uit de fotomap van de school
(`~/brand/aura-scholen/fotos/de-bron-bao-budingen/debron-buiten.jpg`, 640×480), omgezet naar webp
(q82, 56 kB) met een nieuwe alt-tekst die beschrijft wat erop staat: de groene speelplaats met het
houten speeltoestel en kinderen, het schoolgebouw achteraan. De oude jpg is uit `assets/img/`
verwijderd. Even later (zelfde dag, Johan) is ook de figcaption "Het schoolgebouw aan de Linterseweg" van de foto gehaald: je ziet enkel de foto, zonder tekstbalk. De alt-tekst blijft wel staan (voor schermlezers).

## Oranje CTA-band van de startpagina weg (14-12-2026, Johan)

De sectie `.cta--band` onderaan `index.html` ("Kom je kind inschrijven of eerst eens kijken?", met de
twee knoppen "011 58 86 92" en "Mail de directie") is verwijderd. De startpagina eindigt nu met de
sectie 'In de kijker' en loopt daarna direct door naar de oranje footer-balk "Zo bereik je ons" en de
donkere footer. De telefoon en het directieadres staan elders nog op de site (topbalk, contactpagina,
footer). `de-bron-bao-budingen-wit.svg` blijft in gebruik in de footer.

## Drie secties van de startpagina weg, foto's verhuisd (14-12-2026, Johan)

- De **drie foto's** uit de sectie 'In de klas' (lezen in de leeshoek, bewegingsles in de gymzaal,
  knutselen in de kleuterklas) staan nu onder de drie blokken van 'Waar wij voor staan', in dezelfde
  sectie. De fotobijschriften zijn mee verhuisd; de kop en de inleiding van 'In de klas' zijn weg.
- De secties **'In de klas'** (kop "Lezen, bewegen, maken" + inleiding), **'Snel naar'** ("Wat je
  vaak zoekt") en **'Locatie'** ("Waar je ons vindt", met de kaart) zijn van `index.html` gehaald.
  De kaart en het adres staan nog op `contact.html`; de snelkoppelingen naar schooluren, opvang,
  vakanties en documenten staan nog in de footer. Er linkte niets naar de verwijderde ankers.

## De sectie 'Straal. Leer. Leef.' werd 'Waar wij voor staan' (14-12-2026, Johan)

De drie pijlers op `index.html` (Straal / Leer / Leef met hun oude teksten over het CLB, zwemmen en
fruitdag) zijn vervangen door drie waarden in de ik-vorm van de school:

| | kop | tekst | pictogram |
|---|---|---|---|
| 01 | Wij zien je. | Elk kind is anders, en bij ons mag dat. | oog |
| 02 | Wij zorgen. | Voor een warme sfeer, een veilige plek en een luisterend oor. | hart |
| 03 | Wij dagen uit. | Zodat elk kind in zijn eigen tempo groeit en durft te ontdekken. | kiemend plantje |

De blokken houden hun opbouw (gekleurd streepje bovenaan, pictogram in een zacht vlak, nummer, kop,
tekst) en de nummers zijn nu kaal `01`/`02`/`03` zonder rubriekwoord. De sectiekop is aangepast:
eyebrow "Waar wij voor staan", h2 "Wij zien je, wij zorgen, wij dagen uit", lead "Drie dingen die je
bij ons elke dag merkt." De hero-eyebrow houdt het motto uit het logo (`Straal. Leer. Leef. ·
Basisschool De Bron - Budingen`) — dat is een andere plek dan deze sectie.

## Hero-tekst op de startpagina (14-12-2026, Johan)

Twee regels in de hero van `index.html` zijn aangepast:

- de eyebrow las `Straal. Leer. Leef. · Basisschool in Budingen` en leest nu
  `Straal. Leer. Leef. · Basisschool De Bron - Budingen`;
- de lead las "De Bron is een dorpsschool in Budingen, een deelgemeente van Zoutleeuw, met ruim 200
  kinderen. Kleuter- en lager onderwijs, geïnspireerd op christelijke waarden, in scholengroep Aura
  Scholen." en leest nu: "De Bron is de dorpsschool van Budingen, met kleuter- en lager onderwijs voor
  ruim 200 kinderen. Bij ons kent iedereen elkaar. Geïnspireerd op christelijke waarden, deel van Aura
  Scholen. Kom gerust eens kennismaken." (het ontbrekende spatie tussen "elkaar." en "Geïnspireerd"
  uit de aangeleverde tekst is bijgezet.)
- Bij die gelegenheid is het losse testbestand `index-geen-favicon.html` uit de sitemap gehaald: het
  stond niet op de site (absolute `/assets/`-paden, nergens gelinkt) en vervuilde `check_site.py`,
  `measure_pages.py` en `seo.py`. Het bestand staat in `~/sites/_backup/` en is terug te zetten.
- `seo.py --write` schreef daarna `sitemap.xml` en `404.html` opnieuw; check en tweede run geven 0.

## Bestandsstructuur

```
de-bron-budingen/
├── index.html            home (hero met het motto, drie pijlers, snel naar, locatie)
├── onze-school.html      verhaal, team, schoolbestuur, schoolraad, oudercomité Bronouders, CLB
├── schoolvisie.html      pedagogisch project en de vier projecten
├── praktisch.html        schooluren, opvang, afspraken, vakantierooster 2026-2027
├── inschrijven.html      afspraak, instapdata, aanmelden in Zoutleeuw, capaciteit
├── documenten.html       de vijf pdf's
├── contact.html          adres, kaart, opvang, CLB, schoolbestuur
├── README.md
└── assets/
    ├── css/aura-base.css systeem (niet hier wijzigen)
    ├── css/school.css    enkel de schoolspecifieke verschillen
    ├── js/aura.js        menu, tabs, scroll-reveal, jaartal
    ├── fonts/            Open Sans, zelf gehost
    ├── img/              logo's (kleur, wit, mono), favicon-set, kaart.jpg, debron-buiten.webp
    └── docs/             schoolbrochure, anti-pestbeleid, formulieren
```

## Tokens en componenten

Alle kleuren, maten en componenten staan in `assets/css/aura-base.css` (tokens bovenaan in `:root`:
`--oranje`, `--bruin`, `--warmwit`, `--r-*`, `--shadow-*`, …). De master staat in
`~/brand/aura-scholen/web/`; wijzig het systeem daar en kopieer daarna, nooit omgekeerd.
`school.css` bevat enkel: logohoogte, een eenkoloms hero (geen beeld), kleine foto, en
afbreekbare e-mailadressen in de teamkaarten.

## Waar de inhoud vandaan komt

- de oude Joomla-site (gvbsbudingen.be): schoolverhaal, schooluren, opvang, projecten, schoolraad,
  oudercomité, CLB, instapdata en de inschrijfprocedure;
- de schoolbrochure 2025-2026: team met klassen, directie en contactgegevens. De
  e-mailadressen zijn omgezet naar voornaam.naam@aurascholen.be (het domein @korzosg.be
  bestaat niet meer);
- de officiële Vlaamse vakantiekalender 2026-2027 (vlaanderen.be): vakantierooster;
- het schoolbestuur is vervangen door Aura Scholen vzw (niet meer "Sint-Paulus vzw"); enkel de voorzitter
  wordt genoemd.

**Beslist 27-10-2026 (Johan):** de site wordt gebouwd zoals de andere scholen, dus met het
gedeelde `aura-base.css`. Daarbij is één fout in de master gerepareerd: `.cta--band` zette
witte tekst op `--oranje` (#ff6e00, 2,8:1) en staat nu op `--oranje-600` (#cc4f02, 4,5:1).
Die reparatie is doorgevoerd in `~/brand/aura-scholen/web/aura-base.css` en in de kopie van
deze site. **Niet gesynct naar de andere scholen:** `de-oogappel-bubao` gebruikt dezelfde
band op zes pagina's en heeft dezelfde te lage verhouding. De knop `.btn--primair` (wit op
#ff6e00, 2,8:1) is bewust ongewijzigd: dat is de merkkleur van de groep.

## Bewust niet overgenomen

- de jaarkalender 2014-2015 en de kostenraming 2014-2015 (verouderd);
- de frigofiche 2024-2025 (verlopen);
- de opendeurposter van 7 maart 2026 (verlopen);
- de aanmeldtijdlijn 2026-2027 en de vrije-plaatsentabel van 23/05/2026 (verlopen);
- het contactformulier van de oude site (er is geen backend);
- de oudercontacten (data onbekend), een lijst "wat meebrengen" bij inschrijving (niet bevestigd) en een
  instellingsnummer van de school (niet gevonden; 6347/74 is het nummer van het schoolbestuur).

**Ook gerepareerd in de master (27-10-2026):** `web/templates/404.html` zette witte tekst op
#ff6e00 en maakte van élke link in de 404-pagina een oranje knop, ook de link in de voetregel.
De knoppen staan nu op #cc4f02 en alleen de links in de lijst zijn knoppen. Bestaande sites
krijgen die reparatie pas als hun 404 opnieuw gegenereerd wordt.

## Kaart

`assets/img/kaart.jpg` (1200×600) is een statische stitch van OSM-tiles op **zoom 17**, met het
merkteken op 50.864058, 5.094969 — het OSM-punt "GVBS De Bron, Linterseweg 10", bevestigd via
Nominatim. De coördinaten uit de Google-link van de oude site lagen ~110 m oostelijker; die zijn
dus niet gebruikt. Credit "Kaart © OpenStreetMap" staat in de pagina.

## Preview

```bash
cd ~/sites/de-bron-budingen && python3 -m http.server 8100 --bind 0.0.0.0 &
```

`http://192.168.111.2:8100/` (ZeroTier) of `http://192.168.1.116:8100/` (LAN). Poort 8100,
niet 8099 — daar draait de preview van ViaTienen.


## Beslist 27-10-2026 (Johan)

1. **Team** — publiceren zoals het staat, met de vermelding "Samenstelling volgens de
   schoolbrochure 2025-2026" boven het blok. Die vermelding staat er. Zodra de school de
   lijst van het lopende schooljaar doorgeeft, vervang je de namen én haal je de vermelding weg.
2. **Extra vrije dagen en studiedagen** — blijven weg. De pagina toont alleen de officiële
   vakantieperiodes 2026-2027, met de zin dat de school haar eigen vrije dagen en studiedagen
   via de jaarkalender meedeelt.
3. **Primaire knop** — blijft wit op `--oranje` (#ff6e00, 2,81:1). Dat is de merkkleur; de
   hele vloot gebruikt hem zo. Niet "repareren" zonder expliciete vraag van de klant.
4. **Synchroniseren van de systeemfixes** — alleen naar `de-oogappel-bubao` gedaan
   (27-10-2026): daar is `aura-base.css` gelijkgetrokken met de master (de CTA-band stond op
   dezelfde 2,8:1) en is de 404 opnieuw gegenereerd met de gerepareerde template. De andere
   scholen zijn **bewust niet** aangepast; hun 404's houden de oude template tot ze opnieuw
   gegenereerd worden. Back-up van vóór de sync: `~/sites/_backup/de-oogappel-bubao-20261027-1829.tgz`.

## Checklist vóór publicatie

1. Team controleren met de directie (de samenstelling komt uit de brochure 2025-2026; zie ook het schooljaar van de brochure).
2. Vrije plaatsen per leeftijd/leerjaar bevragen en bij de capaciteit zetten indien gewenst.
3. De extra vrije dagen en pedagogische studiedagen van de school toevoegen aan het vakantierooster.
4. De schoolbrochure en formulieren vervangen door die van het lopende schooljaar (nu 2025-2026).
5. De aanmeldperiode voor 2027-2028 invullen zodra de data bekend zijn.
6. Echte foto's van de school toevoegen (nu enkel het gebouw) en de hero eventueel aanpassen.
7. De schoolraadleden controleren (de oude site noemt "drie personen per geleding", maar vermeldt er twee).
8. SEO draaien: `python3 ~/brand/aura-scholen/web/seo.py` (eerst dry-run, dan `--write`), daarna `check_site.py`.
9. Uploaden is een aparte, bewuste stap.

## KORZO in de documenten

De pdf's op deze site zijn de eigen documenten van de school en zijn hier ongewijzigd
overgenomen. Sommige ervan vermelden nog de voormalige scholengemeenschap KORZO (schoolbrochure). Die documenten worden niet herschreven: ze zijn
wat de school heeft uitgegeven. Zodra de school een nieuwe versie aanlevert, vervang je het
bestand in `assets/docs/` en past niets anders aan.

Hetzelfde geldt voor het ondernemingsnummer (0410.414.621) en de vermelding RPR Leuven:
die staan in negen pdf's op de sites (schoolreglementen, brochures, het formulier medicatie,
een nieuwsbrief en het luizenactieplan). Ook die bestanden blijven zoals ze zijn — alleen de
webpagina's, `llms.txt` en de structured data zijn opgeschoond.

## Foto's (29-11-2026)

De site had op één gebouwfoto na geen beeld. Uit de aangeleverde reeks
(`~/brand/aura-scholen/fotos/de-bron-bao-budingen/`, 10 foto's op 2050–2835 px) zijn er acht
gebruikt; elke foto is eerst bekeken voor er een bijschrift op kwam.

| Bestand | Bron | Waar | Bijschrift |
|---|---|---|---|
| `hero-de-bron.webp` (1100×1375) | De Bron 036 | hero homepage, staand 4:5 | — (alt beschrijft de klas) |
| `lezen-leeshoek.webp` | De Bron 077 | fotoband homepage | Lezen in de leeshoek |
| `gymzaal.webp` | De Bron 162 | fotoband homepage | Bewegingsles in de gymzaal |
| `kleuterklas-knutselen.webp` | De Bron 008 | fotoband homepage | Knutselen in de kleuterklas |
| `begeleiding-juf.webp` | De Bron 129 | fotoband Onze school | Samen aan de werkboeken |
| `schilderen-kleuter.webp` | De Bron 152 | fotoband Onze school | Schilderen in de kleuterklas |
| `schilderen-atelier.webp` | De Bron 149 | fotoband Schoolvisie (Muvo) | Aan de schildertafel |
| `samen-lezen.webp` | De Bron 101 | fotoband Schoolvisie | Lezen op de lettermatten |

Niet gebruikt: **De Bron 116** (staand, 0,74 — een 4:3-uitsnede knipt ofwel het gezicht ofwel het
wisbordje weg) en **De Bron 127** (zelfde moment als 129, andere framings).

Werkwijze en valkuilen:
- De hero draagt een **staande** foto; de basis zet `4/3.4` op `.hero-visual .foto`. In
  `school.css` staat daarom `aspect-ratio:4/5` (met `max-width:520px`), en de oude regel
  `.hero--warm .hero-grid{grid-template-columns:1fr}` is vervangen door de tweetrapsgrid van de
  basis — anders staat de foto onder de tekst in plaats van ernaast.
- Foto's die niet 4:3 zijn worden **zelf** naar 4:3 gesneden vóór ze in een `.fotoband` gaan: `127`
  (1,11) sneed via `object-fit:cover` de hoofden van de juf en de meisjes af; `129` (1,25) heeft die
  fout niet. Bijsnijden gebeurt met een bovenmarge van ±35 % zodat gezichten binnen het kader
  blijven.
- Bijschriften beschrijven **alleen wat er te zien is** — geen vestiging, geen naam, geen jaartal.
  Twee leeshoekfoto's kregen een eigen label ("Lezen in de leeshoek" op de homepage, "Lezen op de
  lettermatten" op de schoolvisie) zodat dezelfde tekst niet twee keer opduikt.
- De foto's zijn WebP (96–182 kB per stuk, 1100 px breed) met `width`/`height` in de markup en
  `loading="lazy"` buiten de hero.
