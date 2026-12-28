# Markdown auf einen Blick

[Inhalt](README.md) · [English](../6-markdown.md) · [Nederlands](../nl/6-markdown.md) · **Deutsch** · [Français](../fr/6-markdown.md) · [Español](../es/6-markdown.md)

Diese Schreibweisen können Sie in der Ansicht **Quelltext** und in anderen Texteditoren verwenden. In der normalen Textansicht übernimmt Boekblok die Formatierung.

| Eingabe | Ergebnis |
|---|---|
| `# Title` | Kapiteltitel |
| `## Heading` | Zwischenüberschrift |
| Leerzeile | Neuer Absatz |
| `*words*` | *words* |
| `**words**` | **words** |
| `~~words~~` | Durchgestrichener Text |
| `H~2~O` und `x^2^` | H<sub>2</sub>O und x<sup>2</sup> |
| `<span class="smallcaps">words</span>` | Kapitälchen |
| `***` in einer eigenen Zeile | Szenenwechsel |
| `[words](https://example.com)` | Link |
| `![what it shows](assets/images/boat.jpg "caption")` | Bild |
| `[^1]` und an anderer Stelle `[^1]: text` | Anmerkung |

## Blöcke

Ein Zitat mit Quellenangabe.

```
> The sea was there before us.
>
> — An old skipper
```

Eine Aufzählung, eine nummerierte Liste und eine Aufgabenliste.

```
- bread
- cheese

1. Cast off.
2. Set sail.

- [ ] to do
- [x] done
```

Eine Tabelle.

```
| Day | Tide |
|---|---|
| Monday | 6.12 |
| Tuesday | 7.01 |
```

Ein Gedicht. Jede Verszeile außer der letzten einer Strophe endet mit einem umgekehrten Schrägstrich.

```
<div class="verse">

The boat came in at six,\
and nobody was there.

</div>
```

Ein Brief.

```
<div class="letter">

Dear Anna,

I will be late.

</div>
```

Ein Gespräch.

```
<div class="conversation">

- **Anna:** Where are you?
- **Bram:** Nearly there.

</div>
```

Ein Hinweiskasten. Statt `NOTE` können Sie auch `TIP`, `IMPORTANT`, `WARNING` oder `CAUTION` verwenden.

```
> [!NOTE]
> The tide turns at six.
```

Eine Passage in einer anderen Sprache.

```
<div lang="fr">

Il était une fois un bateau.

</div>
```

---

[← Probleme lösen](5-safe/4-trouble.md) · [Inhalt](README.md) · [Arbeiten mit der Befehlszeile →](7-command.md)
