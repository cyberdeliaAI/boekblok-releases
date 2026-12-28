<p align="center"><img src="images/hero-nl.png" alt="Boekblok voor Mac. Van manuscript tot e-book. De editor in Klassiek met een e-reader naast een geïllustreerd boek."></p>

<p align="center">
<b><a href="../../releases">Downloaden</a></b> &nbsp;·&nbsp;
<b><a href="manual/README.md">Handleiding (Engels)</a></b> &nbsp;·&nbsp;
<b><a href="#vier-keer-gecontroleerd">Zo wordt je boek gecontroleerd</a></b> &nbsp;·&nbsp;
<a href="README.md">English</a>
</p>

Maak een e-book van een Word-bestand, Markdown of platte tekst. Je kunt ook een bestaande EPUB, Kobo EPUB of HTML-publicatie importeren, bewerken en opnieuw uitgeven.

De [boekinspecteur](manual/2-text/6-ebook.md) laat vóór de import zien welke hoofdstukken Boekblok herkent. Beoordeel de voorgestelde scènewisselingen, bekijk de tekst naast het leesvoorbeeld of bewaar een Markdown-kopie met afbeeldingen. Bewaar ook het origineel. Controleer bij ingewikkelde boeken vooral noten, hoofdstukken en opmaak.

## Vier keer gecontroleerd

Aan een mooi e-book dat een winkel terugstuurt heeft niemand iets. Daarom controleert Boekblok je boek terwijl je werkt, en elk bestand nog eens voor je het krijgt.

<img src="images/checks-nl.png" alt="Vier controles. 1: je tekst, meer dan 40 controles. 2: de winkels, meer dan 25 eisen. 3: elk woord vergeleken met je boek. 4: EPUBCheck, geen fouten, of het bestand wordt niet bewaard.">

1. **Je tekst, terwijl je schrijft.** Een afbeelding die weg is, een noot zonder teken in de tekst, een kop die een niveau overslaat, een getypt hoofdstuknummer te veel, aanhalingstekens die niet kloppen, een ISBN met een verkeerd cijfer. *Toon* brengt je naar de plek, en vaak zet één knop het goed.
2. **De regels van de winkels.** Het bestand dat klaar is wordt naast de eisen van Amazon, Apple Books, Google Play, Kobo en distributeurs gelegd: de maat van het omslag, van de afbeeldingen en van het bestand, links naar een andere winkel, een prijs in de tekst.
3. **Elk woord.** Boekblok opent het e-book dat het net maakte en vergelijkt het woord voor woord met je boek. Ontbreekt er iets, dan hoor je dat en krijg je geen bestand.
4. **EPUBCheck.** De openbare controle waarmee winkels een bestand beoordelen is ingebouwd en draait bij elke export, ook zonder internet. Vindt die een fout, dan wordt het bestand niet bewaard en blijft je laatste goede staan.

Je ziet de uitslag bij elk bestand: **EPUBCheck: geen fouten**, **Tekst compleet**. Alles staat in een verslag dat je kunt bewaren. Voor mensen die een boek beluisteren of met grote letters lezen is er nog een test van de pagina’s, en een beoordeling met vijf vragen die alleen een mens kan beantwoorden.

<details>
<summary><b>En zo wordt Boekblok zelf getest</b></summary>
<br>

- Meer dan 3.500 automatische tests.
- We controleren proefboeken in alle twaalf boekthema’s met EPUBCheck.
- Met axe-core testen we de toegankelijkheid van geëxporteerde pagina’s. De handmatige beoordeling vult aan wat die controle niet kan zien.
- De app is gestopt, en de schijf was vol, bij elke stap van het bewaren van een boek. Er ging geen bewaarde tekst verloren.
- We maken alle vijf edities van de [handleiding](manual/README.md) met Boekblok en controleren ze elk met EPUBCheck.

Wat een programma niet kan beloven: een winkel beslist altijd zelf, en alleen jij ziet of een pagina is zoals je hem wilt. Blader je boek dus een keer door voor je het uploadt.

</details>

## Downloaden

Boekblok is alleen beschikbaar voor macOS.

| Je computer | Bestand |
|---|---|
| **Mac met Apple silicon** (M1 en nieuwer) | `Boekblok_…_mac-arm64.dmg` |
| **Mac met een Intel-processor** | `Boekblok_…_mac-x64.dmg` |

Alle bestanden staan onder **[Releases](../../releases)**. Een Mac heeft macOS 14 of nieuwer nodig. Weet je niet welke Mac je hebt, kies dan *Over deze Mac* in het Apple-menu.

**Op een Mac** open je de schijfkopie en sleep je Boekblok naar de map Apps. De bestanden voor de Mac zijn ondertekend, en Apple heeft ze gecontroleerd op schadelijke software.

Met [Homebrew](https://brew.sh/) op een Mac:

```sh
brew install --cask cyberdeliaAI/apps/boekblok
```

Vraagt Homebrew of je de cask vertrouwt? [Bekijk de cask](https://github.com/cyberdeliaAI/homebrew-apps/blob/main/Casks/boekblok.rb) eerst. Met `brew trust --cask cyberdeliaAI/apps/boekblok` geef je alleen Boekblok toestemming. Herhaal daarna de installatie.

**Bijwerken naar 0.3.0** · Kies in 0.2.0 **Boekblok → Zoeken naar updates…**. Gebruik je 0.1.0, installeer de nieuwe versie dan handmatig. Werk een Homebrew-installatie bij met `brew upgrade --cask cyberdeliaAI/apps/boekblok`.

## Drie kamers, één boek

### Schrijven

Links je tekst, rechts de pagina van het e-book. Noten, tabellen, brieven, gedichten en afbeeldingen, als je wilt alleen met het toetsenbord. Verander je het bestand in een ander programma, dan komt dat er vanzelf bij.

<img src="images/write-nl.png" alt="De hoofdstuklijst, de tekst van De controleur en hetzelfde hoofdstuk op een kleine e-reader.">

### Vormgeven

Kies uit twaalf boekthema’s. Nieuw in 0.3.0 zijn Folio, Kathedraal, Salon, Noir, Atlas en Sonnet. Vergelijk hoofdstukopeningen en scènewisselingen met je eigen tekst. Bekijk het resultaat op een e-reader, een telefoon of een tablet, ook met grote letters of op een donkere pagina.

<img src="images/themes.png" alt="Dezelfde eerste pagina van een hoofdstuk in vijf thema’s: Harbour, Ribbon, Undertow, Daylight en Workbench.">

<img src="images/design-nl.png" alt="Zes hoofdstukopeningen in het thema Haven naast een e-reader met toestelrand.">

### Uitgeven

Boekblok gaat door het boek zoals een lezer en een winkel dat zouden doen, zegt waar zij over struikelen en brengt je naar de plek. Daarna maakt het in één keer een editie voor elke winkel, en [controleert ze allemaal](#vier-keer-gecontroleerd).

<img src="images/publish-nl.png" alt="Uitgeven toont geen blokkades of waarschuwingen en herinnert je aan de toegankelijkheidsbeoordeling.">

## De handleiding

<a href="manual/README.md"><img src="images/manual.jpg" width="190" align="right" alt="Het omslag van de handleiding van Boekblok."></a>

Van je eerste manuscript tot een e-book dat je kunt uitgeven.

- [Lees de Engelse handleiding online](manual/README.md).
- Download de EPUB-handleiding in je eigen taal.

[English](https://github.com/cyberdeliaAI/boekblok-releases/releases/download/v0.3.0/Boekblok-manual.epub) · [Nederlands](https://github.com/cyberdeliaAI/boekblok-releases/releases/download/v0.3.0/Boekblok-manual-nl.epub) · [Deutsch](https://github.com/cyberdeliaAI/boekblok-releases/releases/download/v0.3.0/Boekblok-manual-de.epub) · [Français](https://github.com/cyberdeliaAI/boekblok-releases/releases/download/v0.3.0/Boekblok-manual-fr.epub) · [Español](https://github.com/cyberdeliaAI/boekblok-releases/releases/download/v0.3.0/Boekblok-manual-es.epub)

<br clear="right">

## Goed om te weten

- **Gratis, en dat blijft zo.** Hier, op [boekblok.app](https://boekblok.app/nl/) en, voor de Mac, in Homebrew.
- **Je boek blijft op je computer.** Je hebt geen account nodig. Bij het openen en daarna dagelijks controleert Boekblok op updates via GitHub. GitHub ziet je IP-adres, de appversie, de naam van het besturingssysteem en het type processor. Je kunt **Automatisch naar updates zoeken** uitzetten in **Instellingen**.
- **Alleen e-books.** Geen bestanden voor drukwerk, geen PDF. Boeken in het Hebreeuws, Arabisch of een ander schrift van rechts naar links kunnen nog niet.
- **Vijf talen.** De app, hulp en voorbeeldboeken zijn er in het Engels, Nederlands, Duits, Frans en Spaans. De taal van je boek kies je apart.
- **Het schrijft niets voor je.** Er zit geen tekstgenerator in.

## Vragen

Gaat er iets mis, of wil je iets weten? Kijk eerst in de [handleiding](manual/README.md) en [vertel het dan hier](../../issues). Iedereen kan het daar lezen, dus laat wachtwoorden, adressen en bladzijden van je manuscript weg.

## Licentie

Boekblok is gratis te gebruiken, thuis en op je werk, op zoveel computers als je wilt. Het is geen open source: verkoop het niet, verander het niet en bied het niet ergens anders als download aan. Wat je schrijft is van jou, en de e-books die je maakt ook. De volledige voorwaarden staan in [License.txt](License.txt), in het Engels.

Boekblok bevat onderdelen van anderen. [Third-Party Notices.txt](<Third-Party Notices.txt>) noemt ze, met hun licenties.
