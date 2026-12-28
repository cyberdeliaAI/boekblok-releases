<p align="center"><img src="images/hero-nl.png" alt="Boekblok · Van manuscript tot e-book. Tekst en leesvoorbeeld naast elkaar op de Mac."></p>

[English](README.md) · **Nederlands** · [Deutsch](README.de.md) · [Français](README.fr.md) · [Español](README.es.md)

<p align="center"><b><a href="https://github.com/cyberdeliaAI/boekblok-releases/releases/tag/v0.3.0">Downloaden 0.3.0</a></b> &nbsp;·&nbsp; <b><a href="manual/nl/README.md">Handleiding lezen</a></b> &nbsp;·&nbsp; <b><a href="https://github.com/cyberdeliaAI/boekblok-releases/releases/download/v0.3.0/Boekblok-manual-nl.epub">Handleiding als EPUB</a></b> &nbsp;·&nbsp; <b><a href="https://boekblok.app/nl/">boekblok.app</a></b></p>

Maak op je Mac een e-book van een Word-document, Markdown of platte tekst. Je kunt ook een bestaande EPUB, Kobo EPUB of HTML-publicatie importeren, bewerken en opnieuw uitgeven.

In de [Boekinspecteur](manual/nl/2-text/6-ebook.md) zie je vóór het importeren welke hoofdstukken Boekblok herkent. Beoordeel scènewisselingen per stuk of bewaar een Markdown-kopie met afbeeldingen. Bewaar ook het origineel. Vergelijk bij een ingewikkelde opmaak vooral de hoofdstukken en de noten met de bron.

**Vijf talen.** De app, hulp, voorbeeldboeken en handleidingen zijn er in het Engels, Nederlands, Duits, Frans en Spaans. De taal van je boek kies je apart.

## Downloaden

Je hebt macOS 14 of nieuwer nodig. Kies *Over deze Mac* in het Apple-menu om te zien welke chip of processor je hebt. Open de schijfkopie en sleep Boekblok naar de map Apps. Beide versies zijn ondertekend en door Apple gecontroleerd.

| Mac | Boekblok 0.3.0 |
|---|---|
| Apple silicon | [Boekblok_0.3.0_mac-arm64.dmg](https://github.com/cyberdeliaAI/boekblok-releases/releases/download/v0.3.0/Boekblok_0.3.0_mac-arm64.dmg) |
| Intel | [Boekblok_0.3.0_mac-x64.dmg](https://github.com/cyberdeliaAI/boekblok-releases/releases/download/v0.3.0/Boekblok_0.3.0_mac-x64.dmg) |

**[Homebrew](https://brew.sh/)**

```sh
brew install --cask cyberdeliaAI/apps/boekblok
```

Vraagt Homebrew of je de cask vertrouwt? [Bekijk de cask](https://github.com/cyberdeliaAI/homebrew-apps/blob/main/Casks/boekblok.rb) eerst. Met `brew trust --cask cyberdeliaAI/apps/boekblok` geef je alleen Boekblok toestemming. Herhaal daarna de installatie.

**Bijwerken naar 0.3.0** · Maak eerst een reservekopie van je projecten. Kies in 0.2.0 **Boekblok → Zoeken naar updates…**. Gebruik je 0.1.0, installeer de nieuwe versie dan handmatig. Werk een Homebrew-installatie bij met `brew upgrade --cask cyberdeliaAI/apps/boekblok`.

## Drie kamers, één boek

### Schrijven

Bewerk je tekst met het leesvoorbeeld ernaast. Voeg noten, tabellen, brieven, gedichten en afbeeldingen toe. Wil je Markdown in Boekblok bewerken, kopieer het bestand dan naar je project. Een gekoppeld origineel kun je in Boekblok alleen lezen. Je bewerkt het in je eigen teksteditor.

![De lijst met hoofdstukken, de tekst van De controleur en hetzelfde hoofdstuk op een e-reader.](images/write-nl.webp)

### Vormgeven

[Probeer alle twaalf thema’s](https://boekblok.app/nl/#themes) of vergelijk ze in Boekblok met je eigen tekst. Nieuw in 0.3.0 zijn Folio, Kathedraal, Salon, Noir, Atlas en Sonnet. Bekijk hoe hoofdstukken beginnen en scènes wisselen op een e-reader, telefoon of tablet.

![Zes varianten voor de hoofdstuktitel in het thema Haven naast het leesvoorbeeld met toestelrand.](images/design-nl.webp)

### Uitgeven

Controleer je omslag, boekgegevens en toegankelijkheid. Maak een algemene EPUB voor onder meer Apple Books en Kobo, een Kindle-editie of beide. Voetnoten blijven bij het hoofdstuk, eindnoten staan achter in het boek. Met een link gaat de lezer terug naar de tekst.

![Onder Uitgeven zie je de boekgegevens, het omslag en de toegankelijkheidscontrole naast de tekst en het leesvoorbeeld.](images/checks-nl.webp)

## Vier keer gecontroleerd

1. **Je manuscript.** Terwijl je schrijft, wijst Boekblok je bijvoorbeeld op ontbrekende afbeeldingen, overgeslagen kopniveaus en noten zonder verwijzing.
2. **Winkeleisen.** Boekblok controleert de grootte van de bestanden en het omslag en zoekt naar prijzen of links naar andere winkels. Elke winkel beslist zelf over toelating.
3. **Tekstvergelijking.** Boekblok opent elke gemaakte EPUB opnieuw en vergelijkt de tekst met je project. Kijk zelf ook de opmaak na en controleer waar de links naartoe gaan.
4. **EPUBCheck.** De ingebouwde controle werkt offline. Een afgekeurd bestand vervangt je vorige geslaagde export niet. Staat in het verslag dat EPUBCheck niet is uitgevoerd? Controleer het bestand dan voordat je het naar een winkel stuurt.

**Je e-book is klaar** betekent dat de tekstvergelijking en EPUBCheck geen fouten hebben gevonden. Bewaar het verslag per editie en open het boek vóór publicatie op een echt toestel.

![Het exportverslag toont de resultaten voor de algemene EPUB en de Kindle-editie.](images/publish-nl.webp)

<details>
<summary><b>Zo testen we Boekblok</b></summary>

- We voeren meer dan 3.500 automatische tests uit.
- We controleren proefboeken in alle twaalf thema’s met EPUBCheck.
- Met axe-core testen we de toegankelijkheid van geëxporteerde pagina’s. Vijf vragen helpen je om zelf te beoordelen wat de software niet kan vaststellen.
- We simuleren bij elke stap van het opslaan een onderbreking en een volle schijf.
- We maken de vijf edities van de [handleiding](manual/nl/README.md) met Boekblok en controleren ze elk met EPUBCheck.

</details>

## De handleiding

<a href="manual/nl/README.md"><img src="images/manual-nl.jpg" width="145" align="right" alt="De Boekblok-handleiding"></a>

Ligt je manuscript klaar? Begin met *[Een boek in een middag](manual/nl/1-start/2-afternoon.md)*.

- **[Lees de handleiding online](manual/nl/README.md)**
- **[Download de handleiding als EPUB](https://github.com/cyberdeliaAI/boekblok-releases/releases/download/v0.3.0/Boekblok-manual-nl.epub)**

Alle vijf de edities als EPUB

[English](https://github.com/cyberdeliaAI/boekblok-releases/releases/download/v0.3.0/Boekblok-manual.epub) · [Nederlands](https://github.com/cyberdeliaAI/boekblok-releases/releases/download/v0.3.0/Boekblok-manual-nl.epub) · [Deutsch](https://github.com/cyberdeliaAI/boekblok-releases/releases/download/v0.3.0/Boekblok-manual-de.epub) · [Français](https://github.com/cyberdeliaAI/boekblok-releases/releases/download/v0.3.0/Boekblok-manual-fr.epub) · [Español](https://github.com/cyberdeliaAI/boekblok-releases/releases/download/v0.3.0/Boekblok-manual-es.epub)

<br clear="right">

## Goed om te weten

- **Je manuscript blijft op je Mac.** Je kunt offline werken zonder account.
- **Updates.** Bij het openen en daarna dagelijks controleert Boekblok op updates via GitHub. GitHub ziet je IP-adres, de appversie, de naam van het besturingssysteem en het type processor. Je kunt **Automatisch naar updates zoeken** uitzetten in **Instellingen**.
- **Alleen e-books.** Boekblok maakt geen drukbestanden of pdf’s. Schriften die van rechts naar links lopen, worden nog niet ondersteund.
- **Je schrijft zelf.** Boekblok bevat geen tekstgenerator.

## Vragen

Kijk in de [handleiding](manual/nl/README.md) of [stel je vraag op GitHub](https://github.com/cyberdeliaAI/boekblok-releases/issues). Iedereen kan meelezen. Laat wachtwoorden, persoonsgegevens en fragmenten uit je manuscript weg.

## Licentie

Je mag Boekblok gratis gebruiken, thuis en op je werk, op zoveel computers als je wilt. De broncode is gesloten. Je mag de app niet verkopen, aanpassen of openbaar verspreiden. Je teksten en e-books blijven van jou. De volledige voorwaarden en de licenties van derden vind je in deze bestanden. [License.txt](License.txt) · [Third-Party Notices.txt](<Third-Party Notices.txt>)
