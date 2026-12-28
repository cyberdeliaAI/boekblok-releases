# Markdown in één oogopslag

[Inhoud](README.md) · [English](../6-markdown.md) · **Nederlands** · [Deutsch](../de/6-markdown.md) · [Français](../fr/6-markdown.md) · [Español](../es/6-markdown.md)

Gebruik deze tekens in de **Bronweergave** of in een andere teksteditor. In de gewone tekstweergave verzorgt Boekblok de opmaak.

| Je typt | Je krijgt |
|---|---|
| `# Title` | De titel van een hoofdstuk |
| `## Heading` | Een tussenkop in het hoofdstuk |
| Een lege regel | Een nieuwe alinea |
| `*words*` | *words* |
| `**words**` | **words** |
| `~~words~~` | Doorgehaalde woorden |
| `H~2~O` en `x^2^` | H<sub>2</sub>O en x<sup>2</sup> |
| `<span class="smallcaps">words</span>` | Kleinkapitalen |
| `***` op een eigen regel | Een scènewissel |
| `[words](https://example.com)` | Een link |
| `![what it shows](assets/images/boat.jpg "caption")` | Een afbeelding |
| `[^1]` en elders `[^1]: text` | Een noot |

## Blokken

Een citaat met bronvermelding.

```
> The sea was there before us.
>
> — An old skipper
```

Voorbeelden van een opsomming, een genummerde lijst en een takenlijst.

```
- bread
- cheese

1. Cast off.
2. Set sail.

- [ ] to do
- [x] done
```

Een tabel:

```
| Day | Tide |
|---|---|
| Monday | 6.12 |
| Tuesday | 7.01 |
```

Een gedicht. Elke regel eindigt met een backslash, behalve de laatste van een strofe.

```
<div class="verse">

The boat came in at six,\
and nobody was there.

</div>
```

Een brief.

```
<div class="letter">

Dear Anna,

I will be late.

</div>
```

Een gesprek.

```
<div class="conversation">

- **Anna:** Where are you?
- **Bram:** Nearly there.

</div>
```

Een kader. In plaats van `NOTE` kun je ook `TIP`, `IMPORTANT`, `WARNING` of `CAUTION` gebruiken.

```
> [!NOTE]
> The tide turns at six.
```

Een passage in een andere taal.

```
<div lang="fr">

Il était une fois un bateau.

</div>
```

---

[← Problemen oplossen](5-safe/4-trouble.md) · [Inhoud](README.md) · [Werken vanaf de opdrachtregel →](7-command.md)
