# vamp

En adaptiv loopmotor för piano. Fyra ackord, fyra takter, och en motor som
håller spelaren precis på gränsen av vad hon klarar — utan att musiken någonsin
stannar för att motorn tänker.

Ovanpå motorn ligger ett spel: varje anslag bedöms och ger gnistor och kombo,
varje varv ger stjärnor, bandet växer med det du spelar, och nivå, dagens mål,
svit, uppdrag och en samling bär mellan gångerna. Sju spelsätt täcker allt från
barnet som aldrig spelat till jazzpianisten, och *Fritt spel* låter vem som
helst improvisera över bandet.

Hela prototypen är **en fil, noll beroenden** — också bilden: klubben, staden,
flygeln och bandet ritas i koden, utan en enda bildfil. (Undantaget är appikonen
i `icons/`, som webbläsaren behöver som fil för att Vamp ska gå att installera.) Öppna `index.html` i en
webbläsare, anslut ett MIDI-keyboard och tryck *Spela*. Utan MIDI går det att
spela på datorns tangentbord.

```
git clone https://github.com/paokarlsson/vamp.git
open vamp/index.html     # eller: python3 -m http.server, och surfa dit
```

### Utveckla med hot reload

```
docker compose up
```

Surfa till <http://localhost:3000>. Repot monteras in i containern och
webbläsaren laddas om automatiskt när du sparar `index.html`. Inget att
bygga och ingen Dockerfile — bara `node`-imagen och browser-sync via `npx`.

### Fyra skärmar

1. **Välkommen.** *Vamp* över en flygel vid ett fönster mot staden i natt,
   *Spela* och *Så funkar det*. Uppe till höger nivån med titel, sviten och
   dagens mål, och en knapp till samlingen. Den som spelat förut hälsas
   välkommen tillbaka med nivå, svit och dagens minuter.
2. **Vad vill du spela idag?** Sju kort, ett per spelsätt, med tonart och skala
   under och *Kör!*. Den som aldrig spelat får frågan *Hur mycket har du
   spelat?* — Aldrig, Lite, En hel del eller Mycket — som väljer kortet
   (Nybörjare, Ackord och rytm, Mix, Avancerat). Ett kort visar var man står i
   trappan om man spelat det förut.
3. **Spela.** Hela fönstret. Överst varvets ackord — det som klingar i guld —,
   texturen, tempot, notbladet, helskärm och inställningarna. I mitten
   jazzklubben med bandet, och noterna som faller mot klaviaturen. Nederst
   spela/paus och bandet som fyra mätare: padda, hi-hat, bas och trummor, som
   rör sig med musiken när de spelar.
4. **Samlingen**, med flikarna Samling, Statistik och Inställningar.

**Spela/Paus** (eller mellanslag) fryser ljudklockan, så att musik, fallande noter
och motor står still på exakt samma ställe tills du fortsätter. Pausen visar
**dagsresultatet** — ett ord, stjärnor, antal varv, andelen anslag som var Bra
eller bättre, XP och sviten —, dagens mål med de tre uppdragen, och nivån med
XP kvar till nästa. Därifrån går det att byta spelsätt, gå till samlingen eller
hem. Den som lämnar spelskärmen pausar, och kommer tillbaka till samma ställe i
varvet. MIDI kräver Web MIDI (Chrome, Edge, Firefox) och https eller `localhost`.

**Första gången musiken går** står *Lyssna. Spela med. Musiken stannar aldrig.*
i skrivstil över scenen medan bandet räknar in.

**Inställningarna** nås med kugghjulet under spelet, i en låda som inte
pausar — ljudet kan slås av mitt i ett varv —, och som en flik i samlingen.
Där finns keyboardet (anslut, mät, mina toner i appen), bandets ljud,
notbladet, skärmen tänd och **Ny placering**, som glömmer nivån i det
spelsätt du står i och gör om proven från nästa varv. XP, svit och samling
ligger kvar.

**Datorns tangentbord** spelar som i en tracker: nedre bokstavsraden `Z`–`M` är
en oktav från C3 (svarta tangenter på `S D G H J`), övre raden `Q`–`P` fortsätter
från C4 (svarta på `2 3 5 6 7 9 0`). Utan MIDI-keyboard står bokstaven på varje
tangent i bilden. Många tangentbord registrerar bara två eller tre tangenter
samtidigt i vissa kombinationer, så större grepp kan tappa toner.

**Klaviaturen i bilden följer ditt keyboard.** Web MIDI säger inte hur många
tangenter det har, så appen räknar fram det i tre steg, där varje steg går före
det förra:

1. **Namnet.** "Keystation 49" eller "Launchkey 25" ger en standardstorlek
   (25, 32, 37, 49, 61, 76 eller 88).
2. **Det du spelar.** Klaviaturen växer till närmaste standardstorlek som rymmer
   lägsta och högsta ton du spelat, också efter en oktavknapp.
3. **Mät keyboardet.** Tryck på lägsta och högsta tangenten, så är storleken exakt.

Det inlärda och det mätta sparas per enhetsnamn. Toner utanför keyboardet flyttas
i hela oktaver in på det. Scenen är lika bred som fönstret, och tangenterna
blir så breda som det räcker till. Blir vita tangenter smalare än 16 px (88
tangenter på en telefon) markeras delen som varvet använder.

**Helskärm** (knappen överst på spelskärmen, eller `F`) lägger spelskärmen över
hela skärmen. Esc eller `F` igen lämnar. På iPhone går bara video i helskärm,
där syns ingen knapp.

**Skärmen tänd** (i inställningarna) hindrar skärmen från att slockna medan du
spelar, via Screen Wake Lock. Webbläsaren släpper låset när fliken döljs; appen
tar det igen när du kommer tillbaka. Valet sparas, och knappen syns bara i
webbläsare som stöder det.

**Notblad** (ikonen överst på spelskärmen, eller i inställningarna) byter
de fallande noterna mot ett notsystem med G- och F-klav på ett papper över
scenen, där noterna kommer från höger och ska spelas när de når den lodräta
linjen. Klaviaturen ligger kvar under papperet och visar var händerna är. Det
är samma varv, samma klocka och samma bedömning, bara bilden som byts, och det
går att byta mitt i ett varv. Valet sparas.

* Höger hand står i G-klaven och vänster i F-klaven, i den oktav tonerna är
  skrivna. Matchningen bryr sig fortfarande inte om oktaven.
* Förtecknen står efter klaven och följer varvets tonart och skala: A-moll och
  D-dorisk skrivs utan förtecken, F-mixolydisk med två b. En ton som avviker
  får eget tecken vid noten, så harmonisk moll får sitt Giss och bluesen sina
  Ess och B.
* Notvärdet läses ur tonens längd: helnot, halvnot, fjärdedel, åttondel,
  punkterat där det passar. Åttondelar på slaget och dess "och" delar balk.
  En tunn stapel bakom varje not visar hur länge den ska hållas.
* Träffade noter blir gröna och missade röda. Det du spelar syns som en not
  vid linjen, i handens färg eller rött om den inte hörde dit.
* Ackordnamnen står ovanför systemet, taktstrecken där takterna börjar, och
  fingersättningen (i Nybörjare) står som i tryckta noter: höger hand ovanför,
  vänster under.
* Datortangenternas bokstäver står på klaviaturen under papperet, som i
  pianorullen.

### Grundton, skala och spelsätt

Tre val på skärmen *Vad vill du spela idag?*: kortet, tonarten och skalan.
*Mix* betyder att motorn väljer själv, som förut. Valen är filter på det motorn
väljer bland: anpassningen fungerar som vanligt, bara inom det man valt. De
sparas i webbläsaren och kan ändras under spelet — paus, *Byt spelsätt* —
och gäller då från nästa varv som inte redan är lagt.

* **Grundton**: vilken som helst av de tolv. Svarta tangenter mäts redan som
  svårighet, så en tonart med många förtecken syns i nivån.
* **Skala**: dur, moll, harmonisk moll, dorisk, mixolydisk, pentatonisk dur
  och moll, blues. Skalan väljer progressionerna (dorisk i–IV, mixolydisk
  I–bVII, harmonisk moll med V som durackord) och avgör vart en miss faller.
  Pentatonerna lånar dur- och mollprogressionerna, eftersom ackorden under
  är desamma.
* **Spelsätt**: *Mix*, *Nybörjare*, *Ackord och rytm*, *Brutna ackord*,
  *Avancerat*, *Jazz* eller *Fritt spel*. Varje spelsätt har egna
  placeringsprov och minns sin egen nivå.

**Ingen hand spänner över mer än en oktav** inom ett och samma ackord, i
något spelsätt. Därför finns inte längre öppet grepp i en hand (C-G-E', en
decima), vidgat grepp eller delat grepp i en hand.

**Nybörjare är för barn och den som aldrig spelat.** Också det är en trappa,
med samma regler som den nedan, men allt runt omkring är enklare:

* **Bara vita tangenter.** Sex progressioner med två till fyra ackord i C-dur
  och A-moll, och den första är C–F. Grundton och skala går inte att välja.
* **Lugnt tempo:** 56–80 bpm, provet på 64. Bara rak 4/4, ingen swing.
* **Små händer.** Inget grepp är bredare än en sext, så oktavbasen är inte med.
* **Fingersättning på noterna.** Siffran i noten är fingret: 1 är tummen,
  5 lillfingret. Grepp får skolboksfingrar (C-E-G 1-3-5, E-G-C 1-2-5, vänster
  hand spegelvänt). Enstaka toner spelas i ett femtonsläge som ligger kvar så
  länge tonerna ryms, så C–F–G–F blir 1-4-5-4 utan att handen flyttar sig.
  MIDI säger inte vilket finger som tog tangenten, så fingret visas men
  bedöms inte.
* **Samma varv får gå igen.** Tempot byts när nivån flyttar sig, inte för
  omväxlingens skull.

| Steg | Vänster | Höger |
|---|---|---|
| 1 Grundton | — | Grundtonen, hel not |
| 2 Grundton i fjärdedelar | — | Grundtonen på varje slag |
| 3 Grundton och kvint | — | Två toner, ett powerchord |
| 4 Blockackord | — | Blockackord |
| 5 Bas och grundton | Bas, hel not | Grundtonen, hel not |
| 6 Bas och ackord | Bas, hel not | Blockackord |

Efter steg 6 är nästa ställe *Ackord och rytm*, som börjar på blockackord.

**Ackord och rytm är en trappa.** Stegen kommer i ordning, och tre bra varv
låser upp nästa. Två varv under 80 % i rad tar en tillbaka, tyst, och ett
under 60 % räcker.

| Steg | Vänster | Höger |
|---|---|---|
| 1 Blockackord | — | Blockackord |
| 2 Bas och grundton | Bas, hel not | Grundtonen, hel not |
| 3 Bas och ackord | Bas, hel not | Blockackord |
| 4 Växelvis | Bas på de tunga slagen | Två övre toner på de lätta: C-E-G ger G-E' |
| 5 Växelvis med driv | Kvinten på trean | Föregriper nästa ackord på sista "och" |

Ordningen följer den uppmätta svårigheten. Steg 2
finns för att andra handen annars kommer in med ett helt ackord på en gång,
det största hoppet i trappan: där får den i stället en ton i varje hand. Ett nytt
steg kommer i det tempo målnivån räcker till, så det börjar lugnt.

**Brutna ackord är också en trappa**, med samma regler. Proven går på 64 bpm,
och man kastas aldrig in i åttondelar eller Alberti-bas: de kommer först när
stegen under sitter.

| Steg | Vänster | Höger |
|---|---|---|
| 1 Brutet ackord uppåt | — | Tonerna en i taget, bara uppåt; den översta hålls ut |
| 2 Brutna ackord | — | Upp och ned i fjärdedelar: 1-3-5-3 |
| 3 Bas i takt med brutet ackord | Basen på varje ton högern tar | Som steg 1 |
| 4 Bas och brutna ackord | Bas, hel not | Som steg 2 |
| 5 Brutna ackord, åttondelar | — | 1-3-5-3 i åttondelar |
| 6 Alberti-bas | Alberti i åttondelar | Blockackord |

Steg 3 har samma roll som bas och grundton ovan: andra handen kommer in utan
egen rytm.

**Avancerat är för den som redan spelar.** Stegen är komp man hör på skivor,
ordnade efter vad de mäts till vid 80 bpm, och tempot går upp till 132 bpm.
Balladen låter lättast men mäts näst svårast: vänsterns åttondelar hoppar
mellan grundton, kvint och oktav medan högern tar ackord.

| Steg | Vänster | Höger | Mätt vid 80 |
|---|---|---|---|
| 1 Tresillo | Basen i 3+3+2 | Ackordet i samma rytm | 6,6 |
| 2 Walking bass | Grundton, ters, kvint, ledton i fjärdedelar | Ackordet på ettan och tvåans "och" | 8,8 |
| 3 Pumpande åttondelar | Bas och oktav på de tunga slagen | Ackordet på varje åttondel | 9,8 |
| 4 Arpeggio i två händer | Grundton, kvint, oktav | Fortsätter uppåt genom ackordet och vänder | 10,4 |
| 5 Stride | Bas på de tunga slagen, ackord på de lätta | Ackordet hålls från ettan | 10,5 |
| 6 Ballad | 1-5-8-5 i åttondelar | Ackordet på de tunga slagen | 11,6 |
| 7 Brutna ackord, sextondelar | Bas, hel not | 1-3-5-3 i sextondelar | 15,2 |

Spelar du själv en walking bass tystnar bandets bas.

**Jazz har sjuackord och swing.** Fyra egna progressioner (ii–V–I,
turnaround, moll ii–V–i och Imaj7–IVmaj7–iii7–vi7) plus den korta bluesen, i
vilken grundton som helst, alltid swing. Romerska siffror kan nu skrivas
`Imaj7`; `ii7` och `V7` fungerade redan. Sjuackordsprogressionerna är märkta
`only:"jazz"` och dyker inte upp i de andra spelsätten, där blockackorden
annars skulle bli fyrklanger utan förvarning.

| Steg | Vänster | Höger |
|---|---|---|
| 1 Skalgrepp | Grundton och septima, hel not | — |
| 2 Skal och ackord | Skalgreppet | Ters och kvint ovanför |
| 3 Charleston | Skalgreppet på ettan och tvåans "och" | Samma rytm |
| 4 Walking och komp | Walking bass | Rotlösa grepp (ters, kvint, septima) i Charleston |

**Fritt spel är för alla.** Inga toner att träffa och ingen anpassning:
bandet spelar, du hittar på. Ackordtonerna faller som ljusa band i
pianorullen, så man ser nästa ackord komma, och prickar på tangenterna visar
skalan — guld för ackordet som klingar. Det du spelar stiger uppåt ur
tangenterna. En ackordton ger mest poäng, en skalton poäng, en ton nära en
åttondel i takten dubbelt, och en ton utanför skalan bryter bara kombon —
den lyser blekt, inte rött. Den som föregriper nästa ackord med en åttondel
räknas till det nya. Bandet växer med ett lager för varje varv där minst fyra
toner låg i skalan. Progressionen byts var fjärde varv.

**Varje ingång är lätt.** Byter man till en trappa mitt i börjar man på
första steget, i provtempot, och nivån får visa sig igen därifrån. Det man
klarade i ett annat spelsätt flyttar inte med — men har man spelat det nya
spelsättet förut börjar det där man slutade, med ett varvs uppvärmning.

---

## Idén

De flesta övningsappar ställer en fråga, väntar på svar, visar en ruta och
fortsätter. Vamp gör tvärtom: kompet rullar hela tiden, och all anpassning sker
mellan två varv, i övergången, utan avbrott. Framsteg firas — i musiken, med en
crash på ettan — men nivåsänkningar syns inte alls: nästa varv blir bara något
som redan sitter i handen.

Tre påståenden som hela konstruktionen vilar på:

1. **Svårighet är en egenskap hos tonerna, inte hos etiketten.** Motorn prissätter
   material den aldrig sett genom att mäta det. Därför kan biblioteket växa utan
   att motorn byggs om.
2. **Vilan är produkten.** Normaltillståndet efter placeringen är att *inte* höja.
   Att bo på rätt nivå är målet, inte pausen mellan framstegen.
3. **Musiken får aldrig stanna.** Nästa varv beslutas och schemaläggs medan det
   nuvarande fortfarande låter.

Ett fjärde tillkom när motorn väl höll spelaren på rätt nivå:

4. **Att vara på rätt nivå räcker inte för att man ska stanna där.** Motorn
   ser till att varvet går att spela; spelet ser till att det känns i
   stunden och att det finns något att komma tillbaka till. Ingenting i
   spelet påverkar motorn — poängen är belöning, inte mätning.

---

## Spelet: det som får en att stanna

Tre tidsskalor, var och en med sin återkoppling.

**Varje anslag.** Tidsfelet, redan rensat från fördröjning, ger *Perfekt*
(inom 45 ms), *Bra* (inom 100 ms) eller *OK*. Bedömningen står i skrivstil
under kombon uppe till vänster — en per grepp, inte en per ton — och gnistor
stiger ur tangenten i notens färg. Uppe till höger räknas kvällens Perfekt,
Bra och OK, med XP under; i Fritt spel ackordtoner, skaltoner och de utanför.
Kombon räknar träffade toner i rad och ger ×2 vid 10, ×3 vid 25 och ×4 vid 50.
En miss eller en felton nollar den, tyst. Linjen tonerna faller mot glöder och
pulserar med slagen, starkast på ettan, så att tiden syns och inte bara hörs.
Tangenten du håller ned lyser, med ett ljus som stiger upp i fältet.

**Varje varv.** När varvet klingat ut räknas hela varvet, också sista takten
som motorn inte hann se: tre stjärnor från 97 %, två från 90 %, en från 75 %.
Under 75 % syns ingenting. Annars står ett ord i skrivstil mitt på scenen —
*Perfekt!*, *Snyggt!*, *Bra!* eller *Felfritt!* —, varvets XP, och stjärnor
för **varje ackord** med samma gränser, så att man ser var det tog emot: C
★★★, Am ★★★, F ★, G ★★. Ett ackord där man inte hade något att spela får
inga.

Bandet — padda, hi-hat, bas, bastrumma, virvel — sitter på klubbens scen
bakom noterna: keyboardisten, basisten och trummisen, som en svag kontur
innan de kommit in och i neon när de spelar (grönt, blått, lila, hi-hatten i
guld). Under andrum och när du själv spelar basen lyser de blekt. När en ny
musiker kommer in slås en crash på ettan och scenen säger *Basen kommer in*.
Samma crash för ett nytt steg i trappan och för en groove man aldrig spelat.
Överst står varvets fyra takter, och under placeringen *Uppvärmning 2 av 4*.

Motorns tysta prov är inte tyst längre: det heter **bonusvarv**, har en
guldram och ger dubbla poäng. För motorn är det en mätning ~1,1 nivåer över
målet; för spelaren är det en chans. Ett bonusvarv som inte gick är bara ett
varv till — det ger ingen text.

**Mellan gångerna.** Allt sparas i webbläsaren (`vamp.player`).

* **Nivå** räknas ur XP och går bara uppåt: nivå L kräver 120·(L−1)^1,8 XP, så
  de första kommer fort. Den är inte motorns skattning, som kan sjunka och
  aldrig ska synas göra det — den kallas *svårighet* i statistiken.
* **XP följer tid och kvalitet, inte antalet toner.** Varje ton väger 12
  delat med varvets antal toner (bedömning 1–3 gånger kombons multiplikator),
  och stjärnorna ger 3, 8 eller 15 gånger 1 + svårighet/8. Räknat per ton gav
  en robot i Avancerat fjorton gånger så mycket XP i minuten som i
  Nybörjare; nu är det ungefär tre gånger, och det som skiljer är svårigheten
  och kombon, inte tätheten. Fritt spel ger högst 100 XP per varv.
* **Dagens mål** är fem minuter vid pianot, räknat i varv där någon faktiskt
  spelade. Tid, inte poäng, så att det är lika långt på varje nivå. **Sviten**
  är dagar i rad med målet klarat.
* **Tre uppdrag om dagen**, dragna ur datumet (samma hela dagen, också efter
  omladdning) och svårare med nivån: nå kombo 30, spela fem rena varv, spela
  två felfria varv, samla 15 stjärnor, klara ett bonusvarv, spela ett varv
  med hela bandet, eller ackordtoner i Fritt spel — det sista för att locka
  in i det spelsätt man kanske inte provat.
* **Samlingen** är åtta rutor. Fem är utseenden som **låses upp med nivån**,
  så att det alltid finns något strax framför:

  | | | | | |
  |---|---|---|---|---|
  | **Scener** | Jazzklubben (1) | Natten (3) | Neon (6) | Konsertsalen (10) |
  | **Pianon** | Elfenben (1) | Svart lack (4) | Neon (8) | Guld (14) |
  | **Nottema** | Händerna (1) | Regnbåge (2) | Is och eld (7) | Månsken (11) |
  | **Effekter** | Gnistor (1) | Stjärnfall (5) | Noter (9) | Eldflugor (12) |
  | **Titlar** | Nyfiken (1), Kompare (3), Groovare (6), Bandmedlem (9), Bandledare (13), Jazzkatt (18), Virtuos (25) | | | |

  En ny nivå firar det den låste upp. Utseendet rör aldrig motorn eller
  bedömningen. Titeln är den högsta man nått, om man inte valt en annan. I
  Regnbåge och de andra temana blir en missad not grå i stället för röd, så
  att den inte förväxlas med en röd not.

  **Komp** visar varje trappa som en stig: spelade steg, behärskade (tre rena
  varv, en stjärna), och det man inte nått än, låst med streckad kant. Bästa
  tempo sparas per groove, och ett nytt rekord firas. **Progressioner** man
  inte hittat visar bara sin stämning. **Dolda grejer** är sex saker som inte
  står någonstans förrän man hittat dem.
* **Motorns läge sparas per spelsätt.** Den som kommer tillbaka slipper
  placeringen: motorn börjar en nivå under förra skattningen, med osäkerhet
  0,8, och zoomar in därifrån.

Statistiken samlar rekorden (bästa kombo, längsta svit, speltid, träffade
toner) och det som förut låg *under huven*: motorns skattning, varvets form,
profilen och loggen.

---

## Arkitektur

Tretton moduler i `index.html`, i den ordning de bygger på varandra:

| # | Modul | Ansvar |
|---|---|---|
| 1 | Teori | Romerska siffror → tonhöjdsklasser. `bVII`, `vi`, `V7`, `iio`, `Imaj7`. |
| 2 | Röstföring | Ackord → grepp, via billigaste vägen genom hela progressionen. |
| 3 | Bibliotek | 29 progressioner som text, åtta skalor, alla tolv grundtoner. |
| 4 | Texturer | 31 texturer: grepp → faktiska noter, uttryckt i slag. Sju spelsätt. |
| 5 | Svårighet | Noter → formvektor (12 mått) → ett tal. |
| 6 | Axlar | Vad ett varv belastar, axel för axel. |
| 7 | Motor | Skattning, nio-axlig profil, val av nästa varv. |
| 8 | Ljud | Web Audio. Piano, padda, bas, trummor, crash och ett rum — inga samplingar. |
| 9 | Varvet | Schemaläggning, beslutsfönster, mjuka landningar. |
| 10 | MIDI-in | Riktiga anslag, från MIDI eller datorns tangentbord, matchade mot väntade toner. |
| 11 | Bild | Scenerna, flygeln och bandet i neon; fallande noter och klaviatur, eller notblad, på canvas. |
| 12 | Spelet | Bedömning, kombo, stjärnor per varv och ackord, XP och nivå, mål, svit, uppdrag, utseenden, dolda grejer. |
| 13 | Gränssnitt | Skärmarna: välkommen, välj, spela med paus och dagsresultat, samlingen; inställningar, logg. |

### Bilden ritas, den laddas inte

Allt som syns är canvas och CSS. Scenerna är gradienter, suddiga ljuspunkter,
hus med slumpvis tända fönster (samma slump varje gång, så bilden står still),
en sol med ränder och ett rutnät i perspektiv, eller en ridå i veck. Flygeln
och lampan på startsidan är ett par polygoner med kantljus. Musikerna är
linjer i en ruta 0..1 som ritas med glöd när de spelar. Korten och rutorna i
samlingen ritas med samma funktioner i liten skala.

Bakgrunden bakom noterna ritas bara om när något i den ändras — storleken,
scenen, bandets lager — och läggs sedan ut i varje bildruta som en färdig
bild, så att glöden inte kostar något medan man spelar.

### Röstföring är det som gör biblioteket billigt

En progression skrivs som en rad text:

```js
{ id:"andalus", name:"Andalusisk", mood:"dramatisk", scale:"harmonic",
  numerals:["i","VII","VI","V"] }
```

Ingen arrangerar om något per tonart. Röstföringsmotorn söker via dynamisk
programmering den billigaste vägen genom progressionen, där kostnaden är hur
långt rösterna måste flytta sig — och **stänger loopen** genom att koppla sista
greppet tillbaka till det första. Det är därför handen ligger still och det
låter arrangerat i stället för hoppigt. Varje ny progression kostar en rad.

Basen röstförs också som en sluten loop, men med **en oktav per grundton**: samma
ackord ligger på samma ton varje gång det kommer i varvet. En kortaste väg ger
inte det — Canon fick C på både C2 och C3. Registret 36–52 ger högst två lägen
per grundton, så alla kombinationer prövas.

**Basgången** har grundton på ettan, kvint och oktav däremellan, och slaget
före ett ackordbyte leder in i nästa grundton med ett halvtonssteg, från det
håll basen redan står. Tre lägen: lugn när basen just kommit in, driv med
åttondelar när hela kompet är inne, och walking (grundton, ters, kvint, ledton)
när varvet går i swing. Basen är knäppt: en sågtand vars filter öppnar i
anslaget och stänger sig. Det är övertonerna som bär tonen, inte grundtonen
(se "Basen skakar inte högtalaren" nedan).

Paddan och basen följer **ackorden, inte takterna**. Canon har två ackord per
takt och får två anslag per takt; ett ackord som varar två takter slås an igen
vid taktstrecket.

### Svårighet räknas ur noterna

`shapeOf()` mäter de genererade noterna: anslag per sekund, andel anslag som
faktiskt ändrar något, samtidighet, medelintervall per hand, positionsbyten per
takt, bredaste grepp, handoberoende (0 = en hand, 1 = två i samma rytm, 2 = två i
olika rytm), synkopering, andel svarta tangenter, finaste underdelning.

En detalj som visar hållningen: en åttondel på "och" räknas som *underdelning*,
inte som synkopering. Synkopering börjar först när slaget före är tomt.

`costOf()` viktar ihop formvektorn till ett tal, och tempot multipliceras in med
exponent 1,25. En variant = progression × tonart × textur × tempo × taktart ×
swing, vilket ger 504 varianter per progression och tonart — alla med sin egen
mätta svårighet.

**Vikterna i `W` är handsatta gissningar.** De ska skattas ur riktig speldata
tillsammans med spelarförmågan, som i vilken Elo-liknande modell som helst.
Allt annat i arkitekturen bär oavsett vilka vikterna blir.

### Skattningen är hierarkisk

En allmän nivå plus en avvikelse per axel, där avvikelsen krymps mot noll tills
det finns observationer bakom den. Det är enda sättet att bära nio axlar utan
att drunkna i brus — en blek stapel i profilpanelen betyder "för lite data",
och då lånas den allmänna nivån.

Motorn kör tre faser:

* **Placering** — fyra korta prov i stigande svårighet, samma tonart och tempo.
  Den som spelat spelsättet förut hoppar över den (se *Spelet*).
  Avbryts vid första riktiga misslyckandet; ingen ska plöja igenom något som
  uppenbart är för svårt. En enda miss är inget riktigt misslyckande — provens
  första tre takter har ibland bara tre toner — så det krävs två. Samma regel
  gäller taket som ett misslyckat prov sätter: förut räckte det att första
  provet låg under 72 %, så en enda missad ton av Grundtonens två — den ton
  man oftast missar, precis efter att ha klickat — klämde ned hela
  placeringen till golvet, också efter tre felfria prov. Med riktig
  spelare föregås första provet av en takts inräkning, annars når första tonen
  tangenterna innan den hunnit synas. Ett prov räknas som klarat först vid
  90 % — 82 % är ett prov man kämpat sig igenom, inte ett man äger.
  Skattningen läggs strax över det senast klarade, och första varvet **ett steg
  under** den: ett bra första varv avgör om någon stannar kvar, och fel nedåt
  är billigt.
* **Zoom** — målnivån följer skattningen tätt medan osäkerheten krymper
  (σ ← 0,91 σ per varv). Ett felfritt varv säger bara att nivån räcker, inte var
  gränsen går: det driver skattningen uppåt men krymper inte σ. Den som spelar
  felfritt fortsätter alltså uppåt tills gränsen syns.
* **Groove** — motorn bor på nivån. Tre rena varv i rad *och* samlad timing
  (< 60 ms spridning, som datorns tangentbord också klarar) krävs för +0,45 —
  eller mer, om skattningen sprungit ifrån under de rena varven, men högst
  +0,8 åt gången. Under 80 % träffar sänks nivån tyst och nästa varv blir en
  **safe harbour** — ett varv hon redan äger, och som ligger under det nya
  målet.

**Sänkningen går efter det som spelades.** Ett varv under 80 % säger att
gränsen ligger under det varvet, så nästa mål läggs under dess nivå, mer ju
fler missar: 0,3 + 2,5 × (0,8 − träffar). Är två av de tre senaste varven
dåliga följer skattningen med ned direkt, annars drar den upp målet igen.
I simuleringen, där spelaren tappar två nivåer mitt i, tog det tidigare
12–15 varv att hitta tillbaka, och nu tar det ungefär 5.

Var nionde varv lägger motorn in ett **bonusvarv** ~1,1 nivåer över målet. Går
det bra (≥ 85 %) är målet för lågt och höjs; går det dåligt loggas ingenting
dramatiskt, och nästa varv landar mjukt. Förut var provet tyst; nu syns det,
med guldram och dubbla poäng — samma mätning, men för spelaren en chans i
stället för ett test.

Skattningen har tak på 30, inte 14 som förut: Avancerat och Jazz i 132 bpm
mäts över 20, och en van spelare slog i taket långt innan.

Två skyddsmekanismer värda att känna till:

* En axel som spelaren visat sig svag på får inte dra ner den *allmänna*
  skattningen — negativa signaler dämpas med upp till 55 % när svag axel belastas.
* Motorn staplar aldrig två kända svaga axlar i samma varv.

### Paddan slås an på slaget

Paddan svällde förut upp exponentiellt under en halv sekund. En sådan kurva
ligger nära noll större delen av tiden, så paddan hördes först 350 ms efter
ettan och lät som att den kom in för sent. Nu har den en rak attack på 20 ms,
sjunker sedan mjukt till en jämn nivå och klingar ut en liten bit in i nästa
ackord, så att inget glapp uppstår.

### Pianot, rummet och crashen

Både bandets piano och dina egna toner går genom samma röst: tolv övertoner
som faller av uppåt (en `PeriodicWave`), två svängningar en hårsmån isär för
liv, ett lågpassfilter som öppnar i anslaget och stänger sig — ljust anslag,
mjuk klang, och hårdare anslag öppnar mer — och en kort filtrerad brusknäpp
som hammare. Låga toner klingar längre än höga. Förut var det en triangelvåg
med en sinus en oktav upp, och det lät som en leksak.

Allt går också till ett **rum**: ett genererat impulssvar, brus som klingar av
på knappt två sekunder, lite dovare än det kom in, i en `ConvolverNode`. Ingen
fil att ladda. Bandet skickas dit genom en egen nod som tystnar med resten av
bandet när ljudet slås av; det du själv spelar går dit direkt.

En **crash** — brus genom högpass med lång avklingning och mycket rum — slås
på ettan när något nytt kommer in. Två firanden på samma slag ger en crash.

Hi-hattens "och" swingar nu med resten när varvet går i swing.

### Ljudet slår aldrig i taket, och raspar inte

Kompet ensamt når nästan fullt utslag, och spelarens egna toner läggs ovanpå.
Därför går allt genom lägre master, kompressor, en hård begränsare och sist en
mjuk klippning som är rak upp till 0,8. Spelarens toner klingar av som en
pianoton även om tangenten hålls, och tystnar helt efter tio sekunder, så ett
tappat note-off lämnar ingen ton kvar som låter för alltid.

Kompressorn ska bara hålla ihop bandet: 2:1 från −14 dB, 15 ms attack. Förut tog
den i med 4:1 från −16 dB och 3 ms attack, och bastrumman fick den att dra ned
upp till 7 dB på varje etta och trea. Så snabb reglering följer basens
svängningar, och allt som klingade samtidigt — ackordet spelaren just slog an —
fick ett raspigt skorr. Topparna tar begränsaren. Dessutom:

* Bastrumman är svagare. Den var starkast av allt i bandet och drev kompressorn.
* Basen har ingen sinus en oktav under längre. Där hamnade den på 16–41 Hz:
  infraljud som inga små högtalare återger, men som tog plats i kompressorn och
  får membranen att rassla.
* En kort baston hann inte sjunka ned till sin kropp innan den släpptes, och nivån
  hoppade — ett litet knäpp på basens åttondelar i 120 och 132 bpm. Nu kortas
  kroppen så att den alltid är klar före släppet.
* Paddans filter öppnar till högst 1,8 kHz (var 2,3), så att sågtänderna inte
  surrar under pianot.

Mätt offline i webbläsaren, fullt komp och spelarens toner i 120 bpm: den
sämsta procenten av alla 10 ms-bitar hade förut omkring 5 % distorsion (26 dB
under signalen), nu 0,2 % (55 dB). Priset är att allt låter ungefär 2 dB svagare.

### Basen skakar inte högtalaren

Det vibrerade ändå, och det var inte kompressorn: mätt på samma sätt rör den sig
under 1 dB, och drygt 1 dB när spelaren slår an så hårt det går. Det var basen.
Dess grundton ligger på 33–82 Hz, där en laptop, platta eller telefon inte ger
något ljud men membranet rör sig som mest. Med triangel och en sinus på samma ton
satt nästan all energi just där: basen var det som hördes *minst* i bandet
(A-vägt −47 dB, svagare än paddan) och det som skakade högtalaren *mest* (−25 dB
under 100 Hz, 11 dB mer än bastrumman).

Nu är basen en sågtand genom samma lågpass, med ett högpass på 70 Hz som tar
ned grundtonen på de lägsta tonerna (omkring 10 dB på 41 Hz, 2 dB på 82 Hz).
Övertonerna på 80–350 Hz bär tonen, och örat hör grundtonen ur dem även där
högtalaren inte kan spela den. Basen ensam: A-vägt −45 dB, alltså lite tydligare,
och 12 dB mindre under 100 Hz. Hela mixen låter lika starkt som förut men har
4–7 dB mindre under 100 Hz. Det som finns kvar där är bastrummans anslag och
spelarens egna bastoner.

### Beslutsfönstret

`commitLoop()` körs senast en takt före sista tonen i varvet, och räknar bara på
de anslag som redan passerat. Beslutet appliceras på nästa etta. Därför finns
ingen lucka mellan varven — och därför är utvärderingen alltid gjord på
verkligt spelat material, aldrig på en gissning om resten av varvet.

Runt det ligger tre musikaliska knep: **andrum** (trummorna ut ett varv),
**förhandsvisning** (appen spelar vänsterhanden själv ett varv innan spelaren
får ta över den) och lager som byggs upp padda → hi-hat → bas → bastrumma →
virvel, ett per bra varv (≥ 90 %) från första provet. Fullt komp efter fyra bra
varv; ett dåligt varv tar inget ut.

### MIDI-in: ett anslag letar upp sin ton

Med en riktig spelare är ingenting avgjort i förväg. Varje väntad ton är en
miss tills ett anslag hittar den: samma tonklass, inom ett tidsfönster på
högst 200 ms (smalare vid högt tempo), närmast i tid. Oktaven spelar ingen roll,
så att ett litet keyboard räcker. Ett anslag som inte hittar någon ton är en
felton och kostar en halv miss, eftersom ett grepp med en ton för mycket inte
är samma sak som en ton som aldrig kom.

Tiden mäts mot det som **hörs**, inte mot det som schemalagts. Annars skulle
ljudkortets fördröjning få varje spelare att verka släpa. Klockan är
`ctx.currentTime` minus fördröjningen ut till högtalaren, hållen som en jämn
förskjutning mot `performance.now()`: den glider mot rätt värde, högst 3 ms per
bildruta, och står still under paus. Webbläsarens rapporterade fördröjning
(`outputLatency`, som även `getOutputTimestamp()` bygger på) kan hoppa hundratals
millisekunder mellan två bildrutor, och följd rakt av får det bilden att flimra.
Samma klocka styr bilden och tidsstämplar anslagen, så de fallande noterna når
klaviaturen när tonen faktiskt låter, och tidsspridningen som motorn mäter är
spelarens, inte ljudkortets.

**Fördröjning som ingen rapporterar lär sig appen.** Webbläsaren vet ofta
inte hur lång tid ljudet tar genom Bluetooth-hörlurar eller en extern
ljudenhet, och keyboardet har sin egen. Allt sådant syns som att varje anslag
kommer lika mycket för sent. Efter varje varv tas medianen av avvikelserna,
och tidsfönstret flyttas dit; kvar blir spridningen, som är spelarens. Långt
ifrån tas stora steg, så en okänd fördröjning hittas på ett varv eller två.
För att en stor fördröjning alls ska synas räknas närmaste ton upp till 350 ms
bort, också utanför fönstret. Flyttades fördröjningen mycket under ett
placeringsprov görs provet om — det mätte klockan, inte spelaren. Värdet sparas
per keyboard och visas bredvid det, tillsammans med den fördröjning
webbläsaren själv rapporterar (*ljud ut*). Priset: den som jämnt släpar efter
tolkas som fördröjning, inte som ett timingfel.

I ett test i webbläsaren med en spelare som alltid slår an 280 ms efter
tonen blev förut varje varv 0 %. Nu görs första provet om och resten går
igenom.

Spelarens egna toner går genom appens piano (*Mina toner i appen*). De kommer
alltid så mycket efter tangenten som ljudet ut tar, och det går inte att
räkna bort. Har keyboardet egna högtalare, stäng av det: då hörs tonen direkt.
Appen föreslår det vid start när ljudet ut är över 40 ms, och valet sparas
per keyboard.

### Missar låter, de tystnar inte

En missad ton spelas som närmaste skalton, svagare och kortare. Den passerar som
en dissonans i stället för som ett hål. Progressionen roterar dessutom på sin
egen, långsammare klocka — ny harmonik är stor musikalisk variation till nästan
ingen motorisk kostnad, och ska inte konkurrera om samma
en-axel-i-taget-budget som texturen.

---

## Vad som är mätt och vad som är gissat

| | |
|---|---|
| **Riktig** | Röstföring, formvektor, skattningsmatematiken, vallogiken, ljudet, bilden. |
| **Gissad** | Alla vikter i `W`, belastningskurvorna i `loadOf()`, trösklarna i motorn, tidsfönstret och feltonskostnaden i MIDI-matchningen. |

## Nästa steg

* Kalibrera `W` och axelbelastningarna mot riktig speldata i stället för mot magkänsla.
* Kalibrera tidsfönstret och feltonskostnaden mot riktiga spelare.
* Skatta spelarförmåga och materialsvårighet i samma modell, inte var för sig.
* Bredda biblioteket — det är, som sagt, en rad text per progression.

## Publicering

Varje push till `main` publicerar sajten via GitHub Pages
(`.github/workflows/pages.yml`). Ingen byggkedja: reporoten laddas upp som den
är, så `index.html` hamnar på rotadressen.

> **Engångssteg innan första deployen går igenom:** slå på Pages under
> *Settings → Pages* och välj **Source: GitHub Actions**. Workflowen kan inte
> göra det åt sig själv — `GITHUB_TOKEN` har `pages: write`, men att *skapa*
> Pages-sajten kräver admin. Kör sedan om workflowen från Actions-fliken
> (den har `workflow_dispatch`).

Sajten hamnar på `https://paokarlsson.github.io/vamp/`.

## Filer

```
index.html                    hela prototypen: teori, motor, ljud, MIDI, bild, spel, gränssnitt
compose.yaml                  utvecklingsserver med live reload (docker compose up)
.github/workflows/pages.yml   deploy till GitHub Pages vid push till main
README.md                     den här filen
manifest.webmanifest          gör Vamp installerbar som webapp
sw.js                         service worker: nätverk först, cache som reserv, så att Vamp startar utan nät
icons/                        appikonen: tre pianotangenter i en loop av guld (SVG, maskerbar variant, PNG)
```

Vamp går att installera som webapp (Chrome, Edge, Safari: *Lägg till på
hemskärmen*). Service workern hämtar alltid från nätet först och sparar svaren,
så den installerade appen startar också utan nät. Höj `CACHE` i `sw.js` när
listan över förcachade filer ändras. PNG-ikonerna renderas från SVG-filerna.
