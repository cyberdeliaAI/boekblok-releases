# Markdown en un coup d’œil

[Sommaire](README.md) · [English](../6-markdown.md) · [Nederlands](../nl/6-markdown.md) · [Deutsch](../de/6-markdown.md) · **Français** · [Español](../es/6-markdown.md)

Utilisez ces signes dans la vue **Code source** ou dans un autre éditeur. En mode texte, Boekblok se charge de la mise en forme.

| Saisie | Résultat |
|---|---|
| `# Title` | Titre de chapitre |
| `## Heading` | Intertitre |
| Ligne vide | Nouveau paragraphe |
| `*words*` | *words* |
| `**words**` | **words** |
| `~~words~~` | Texte barré |
| `H~2~O` et `x^2^` | H<sub>2</sub>O et x<sup>2</sup> |
| `<span class="smallcaps">words</span>` | Petites capitales |
| `***` sur une ligne à part | Changement de scène |
| `[words](https://example.com)` | Lien |
| `![what it shows](assets/images/boat.jpg "caption")` | Image |
| `[^1]` et, ailleurs, `[^1]: text` | Note |

## Blocs

Une citation avec sa source.

```
> The sea was there before us.
>
> — An old skipper
```

Une liste à puces, une liste numérotée et une liste de tâches.

```
- bread
- cheese

1. Cast off.
2. Set sail.

- [ ] to do
- [x] done
```

Un tableau.

```
| Day | Tide |
|---|---|
| Monday | 6.12 |
| Tuesday | 7.01 |
```

Un poème. Terminez chaque vers par une barre oblique inversée, sauf le dernier de chaque strophe.

```
<div class="verse">

The boat came in at six,\
and nobody was there.

</div>
```

Une lettre.

```
<div class="letter">

Dear Anna,

I will be late.

</div>
```

Une conversation.

```
<div class="conversation">

- **Anna:** Where are you?
- **Bram:** Nearly there.

</div>
```

Un encadré. Vous pouvez remplacer `NOTE` par `TIP`, `IMPORTANT`, `WARNING` ou `CAUTION`.

```
> [!NOTE]
> The tide turns at six.
```

Un passage dans une autre langue.

```
<div lang="fr">

Il était une fois un bateau.

</div>
```

---

[← Résoudre les problèmes](5-safe/4-trouble.md) · [Sommaire](README.md) · [Utiliser la ligne de commande →](7-command.md)
