# Werken vanaf de opdrachtregel

[Inhoud](README.md) · [English](../7-command.md) · **Nederlands** · [Deutsch](../de/7-command.md) · [Français](../fr/7-command.md) · [Español](../es/7-command.md)

Je kunt Boekblok ook vanuit Terminal gebruiken. Het programma staat in `/Applications/Boekblok.app/Contents/MacOS/boekblok`. Het gebruikt dezelfde functies als de app.

Met deze opdrachten maak je een boek, controleer je het en exporteer je twee edities. Zorg dat de doelmap `ebooks` al bestaat.

```
boekblok new "The Harbour" --from harbour.docx --author "A. Writer"
boekblok check "The Harbour"
boekblok build "The Harbour" --profile universal --profile kindle --out ebooks
```

| Opdracht | Functie |
|---|---|
| `new` | Maakt een boek van een Word-document, EPUB, Markdown-bestand, map of ZIP-archief. |
| `check` | Toont de meldingen. Met `--epub` controleer je ook een bestaande EPUB. |
| `build` | Maakt de e-books, leest ze terug en controleert ze. |
| `accept` | Legt vast waarom je een melding accepteert. |
| `info` | Toont de inhoud van een boek. |
| `diff` | Vergelijkt twee e-books op verschillen die voor de lezer van belang zijn. |
| `exports` | Toont eerdere exports en geeft aan welke verouderd zijn. |
| `pack`, `unpack` | Verpakt het boek in één bestand of pakt het weer uit. |

Voeg `--help` toe voor uitleg over een opdracht. De meeste opdrachten ondersteunen `--json` voor verwerking in een ander programma. De opdracht `build` geeft alleen afsluitcode 0 als alle bestanden zijn gemaakt, vergeleken en met EPUBCheck gecontroleerd.

---

[← Markdown in één oogopslag](6-markdown.md) · [Inhoud](README.md) · [Sneltoetsen →](8-keys.md)
