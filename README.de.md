<p align="center"><img src="images/hero-de.png" alt="Boekblok · Vom Manuskript zum E-Book. Text und Lesevorschau nebeneinander auf dem Mac."></p>

[English](README.md) · [Nederlands](README.nl.md) · **Deutsch** · [Français](README.fr.md) · [Español](README.es.md)

<p align="center"><b><a href="https://github.com/cyberdeliaAI/boekblok-releases/releases/tag/v0.3.0">Download 0.3.0</a></b> &nbsp;·&nbsp; <b><a href="manual/de/README.md">Handbuch lesen</a></b> &nbsp;·&nbsp; <b><a href="https://github.com/cyberdeliaAI/boekblok-releases/releases/download/v0.3.0/Boekblok-manual-de.epub">Handbuch als EPUB</a></b> &nbsp;·&nbsp; <b><a href="https://boekblok.app/de/">boekblok.app</a></b></p>

Erstellen Sie auf dem Mac ein E-Book aus einem Word-Dokument, einer Markdown-Datei oder reinem Text. Sie können auch eine vorhandene EPUB-, Kobo-EPUB- oder HTML-Datei importieren, bearbeiten und als neue Ausgabe veröffentlichen.

Im [Buchinspektor](manual/de/2-text/6-ebook.md) sehen Sie vor dem Import, welche Kapitel Boekblok erkannt hat. Prüfen Sie die Szenenwechsel einzeln oder speichern Sie eine Kopie als Markdown mit Bildern. Bewahren Sie das Original auf. Vergleichen Sie bei aufwendig gestalteten Büchern insbesondere Kapitel, Anmerkungen und Formatierung mit der Vorlage.

**Fünf Sprachen.** App, Hilfe, Beispielbuch und Handbuch stehen auf Englisch, Niederländisch, Deutsch, Französisch und Spanisch zur Verfügung. Die Sprache Ihres Buches legen Sie unabhängig davon fest.

## Download

Sie benötigen macOS 14 oder neuer. Unter *Über diesen Mac* im Apple-Menü sehen Sie, welchen Chip oder Prozessor Ihr Mac hat. Öffnen Sie die DMG-Datei und ziehen Sie Boekblok in den Ordner „Programme“. Beide Versionen sind signiert und von Apple geprüft.

| Mac | Boekblok 0.3.0 |
|---|---|
| Apple silicon | [Boekblok_0.3.0_mac-arm64.dmg](https://github.com/cyberdeliaAI/boekblok-releases/releases/download/v0.3.0/Boekblok_0.3.0_mac-arm64.dmg) |
| Intel | [Boekblok_0.3.0_mac-x64.dmg](https://github.com/cyberdeliaAI/boekblok-releases/releases/download/v0.3.0/Boekblok_0.3.0_mac-x64.dmg) |

**[Homebrew](https://brew.sh/)**

```sh
brew install --cask cyberdeliaAI/apps/boekblok
```

Wenn Homebrew um Bestätigung bittet, [prüfen Sie zuerst den Cask](https://github.com/cyberdeliaAI/homebrew-apps/blob/main/Casks/boekblok.rb). Mit `brew trust --cask cyberdeliaAI/apps/boekblok` stufen Sie nur Boekblok als vertrauenswürdig ein. Wiederholen Sie anschließend die Installation.

**Update auf 0.3.0** · Sichern Sie zuerst Ihre Projekte. Wählen Sie in 0.2.0 **Boekblok → Nach Updates suchen…**. Bei Version 0.1.0 installieren Sie die neue Version von Hand. Für eine Installation über Homebrew verwenden Sie `brew upgrade --cask cyberdeliaAI/apps/boekblok`.

## Ein Buch, drei Bereiche

### Schreiben

Bearbeiten Sie Ihren Text direkt neben der Lesevorschau. Fügen Sie Anmerkungen, Tabellen, Briefe, Gedichte und Bilder ein. Um eine Markdown-Datei in Boekblok zu bearbeiten, kopieren Sie sie in das Projekt. Eine verknüpfte Originaldatei ist in Boekblok schreibgeschützt. Bearbeiten Sie sie in Ihrem gewohnten Texteditor.

![Die Kapitelliste, der Text von „Die Prüferin“ und dasselbe Kapitel auf einem E-Reader.](images/write-de.webp)

### Gestalten

[Probieren Sie alle zwölf Themen aus](https://boekblok.app/de/#themes) oder vergleichen Sie sie in Boekblok anhand Ihres Textes. Neu in 0.3.0 sind Folio, Kathedrale, Salon, Noir, Atlas und Sonett. Sehen Sie sich Kapitelanfänge und Szenenwechsel in der Vorschau für E-Reader, Smartphone und Tablet an.

![Sechs Varianten für den Kapiteltitel im Thema Hafen neben der Vorschau mit Geräterahmen.](images/design-de.webp)

### Veröffentlichen

Prüfen Sie Cover, Buchdetails und Barrierefreiheit. Exportieren Sie ein EPUB für Apple Books, Kobo und weitere Shops, eine Kindle-Ausgabe oder beides. Fußnoten bleiben beim jeweiligen Kapitel, Endnoten stehen am Ende des Buches. Ein Link führt zurück zur Textstelle.

![Unter „Veröffentlichen“ sehen Sie Details, Cover und die Prüfung der Barrierefreiheit neben Text und Vorschau.](images/checks-de.webp)

## Vier Prüfungen für Ihr Buch

1. **Manuskript.** Beim Schreiben weist Boekblok unter anderem auf fehlende Bilder, übersprungene Überschriftenebenen und Anmerkungen ohne Verweis hin.
2. **Vorgaben der Shops.** Boekblok prüft Dateigrößen und Covermaße und sucht nach Preisangaben und Links zu anderen Shops. Über die Aufnahme entscheidet jeder Shop selbst.
3. **Textvergleich.** Boekblok öffnet jede erstellte EPUB-Datei erneut und vergleicht den Text mit Ihrem Projekt. Prüfen Sie die Formatierung und die Ziele der Links auch selbst.
4. **EPUBCheck.** Die integrierte Prüfung läuft offline. Bei einem Fehler bleibt die letzte erfolgreich exportierte Datei erhalten. Falls EPUBCheck laut Bericht nicht ausgeführt wurde, prüfen Sie die Datei, bevor Sie sie einreichen.

**Ihr E-Book ist fertig** bedeutet, dass Textvergleich und EPUBCheck keine Fehler gefunden haben. Speichern Sie den Bericht für jede Ausgabe und öffnen Sie das Buch vor der Veröffentlichung auf einem Lesegerät.

![Der Exportbericht zeigt die Ergebnisse für das allgemeine EPUB und die Kindle-Ausgabe.](images/publish-de.webp)

<details>
<summary><b>So testen wir Boekblok</b></summary>

- Wir führen mehr als 3.500 automatisierte Tests durch.
- Wir prüfen Beispielbücher in allen zwölf Themen mit EPUBCheck.
- Mit axe-core prüfen wir die exportierten Seiten auf Barrierefreiheit. Fünf Fragen helfen Ihnen bei der Beurteilung von Aspekten, die sich nur von Hand prüfen lassen.
- Wir simulieren bei jedem Speicherschritt einen Abbruch und einen vollen Datenträger.
- Alle fünf Ausgaben des [Handbuchs](manual/de/README.md) erstellen wir mit Boekblok und prüfen sie einzeln mit EPUBCheck.

</details>

## Das Handbuch

<a href="manual/de/README.md"><img src="images/manual-de.jpg" width="145" align="right" alt="Das Boekblok-Handbuch"></a>

Ihr Manuskript ist fertig? Beginnen Sie mit *[Ein Buch an einem Nachmittag](manual/de/1-start/2-afternoon.md)*.

- **[Handbuch online lesen](manual/de/README.md)**
- **[Handbuch als EPUB herunterladen](https://github.com/cyberdeliaAI/boekblok-releases/releases/download/v0.3.0/Boekblok-manual-de.epub)**

Alle fünf Ausgaben als EPUB

[English](https://github.com/cyberdeliaAI/boekblok-releases/releases/download/v0.3.0/Boekblok-manual.epub) · [Nederlands](https://github.com/cyberdeliaAI/boekblok-releases/releases/download/v0.3.0/Boekblok-manual-nl.epub) · [Deutsch](https://github.com/cyberdeliaAI/boekblok-releases/releases/download/v0.3.0/Boekblok-manual-de.epub) · [Français](https://github.com/cyberdeliaAI/boekblok-releases/releases/download/v0.3.0/Boekblok-manual-fr.epub) · [Español](https://github.com/cyberdeliaAI/boekblok-releases/releases/download/v0.3.0/Boekblok-manual-es.epub)

<br clear="right">

## Gut zu wissen

- **Ihr Manuskript bleibt auf dem Mac.** Sie können ohne Konto offline arbeiten.
- **Updates.** Beim Start und danach einmal täglich sucht Boekblok auf GitHub nach Updates. GitHub erhält Ihre IP-Adresse, die App-Version, den Namen des Betriebssystems und den Prozessortyp. Unter **Einstellungen** können Sie **Automatisch nach Updates suchen** deaktivieren.
- **Nur E-Books.** Boekblok erstellt weder Druckdateien noch PDFs. Schriften, die von rechts nach links laufen, werden noch nicht unterstützt.
- **Sie schreiben selbst.** Boekblok enthält keinen Textgenerator.

## Fragen

Schlagen Sie im [Handbuch](manual/de/README.md) nach oder [stellen Sie Ihre Frage auf GitHub](https://github.com/cyberdeliaAI/boekblok-releases/issues). Die Beiträge sind öffentlich. Veröffentlichen Sie dort keine Passwörter, persönlichen Daten oder Auszüge aus Ihrem Manuskript.

## Lizenz

Sie dürfen Boekblok privat und beruflich kostenlos auf beliebig vielen Computern nutzen. Der Quellcode ist nicht öffentlich. Sie dürfen die App weder verkaufen noch verändern oder öffentlich weiterverbreiten. Die Rechte an Ihren Texten und E-Books bleiben bei Ihnen. Die vollständigen Bedingungen und die Lizenzen Dritter finden Sie in diesen Dateien. [License.txt](License.txt) · [Third-Party Notices.txt](<Third-Party Notices.txt>)
