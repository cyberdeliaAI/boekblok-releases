# Markdown at a glance

These signs are for the **Source view**, and for texts that you write in another program. In the text view you need none of them.

| You type | You get |
|---|---|
| `# Title` | The title of a chapter |
| `## Heading` | A heading within the chapter |
| An empty line | A new paragraph |
| `*words*` | *words* |
| `**words**` | **words** |
| `~~words~~` | Words struck through |
| `H~2~O` and `x^2^` | H<sub>2</sub>O and x<sup>2</sup> |
| `<span class="smallcaps">words</span>` | Small capitals |
| `***` alone on a line | A break between scenes |
| `[words](https://example.com)` | A link |
| `![what it shows](assets/images/boat.jpg "caption")` | An image |
| `[^1]` and elsewhere `[^1]: text` | A note |

## Blocks

A quotation with its source:

```
> The sea was there before us.
>
> — An old skipper
```

A list, a numbered list and a list of tasks:

```
- bread
- cheese

1. Cast off.
2. Set sail.

- [ ] to do
- [x] done
```

A table:

```
| Day | Tide |
|---|---|
| Monday | 6.12 |
| Tuesday | 7.01 |
```

Verse, in which each line ends with a backslash except the last of a stanza:

```
<div class="verse">

The boat came in at six,\
and nobody was there.

</div>
```

A letter:

```
<div class="letter">

Dear Anna,

I will be late.

</div>
```

A conversation:

```
<div class="conversation">

- **Anna:** Where are you?
- **Bram:** Nearly there.

</div>
```

A callout. The word may also be *tip*, *important*, *warning* or *caution*:

```
> [!NOTE]
> The tide turns at six.
```

A passage in another language:

```
<div lang="fr">

Il était une fois un bateau.

</div>
```
