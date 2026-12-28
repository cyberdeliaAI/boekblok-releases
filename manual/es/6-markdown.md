# Markdown de un vistazo

[Índice](README.md) · [English](../6-markdown.md) · [Nederlands](../nl/6-markdown.md) · [Deutsch](../de/6-markdown.md) · [Français](../fr/6-markdown.md) · **Español**

Use estos signos en la vista **Código fuente** o en otro editor. En la vista de texto, Boekblok se ocupa del formato.

| Entrada | Resultado |
|---|---|
| `# Title` | Título de capítulo |
| `## Heading` | Encabezado dentro del capítulo |
| Línea vacía | Párrafo nuevo |
| `*words*` | *words* |
| `**words**` | **words** |
| `~~words~~` | Texto tachado |
| `H~2~O` y `x^2^` | H<sub>2</sub>O y x<sup>2</sup> |
| `<span class="smallcaps">words</span>` | Versalitas |
| `***` en una línea aparte | Cambio de escena |
| `[words](https://example.com)` | Enlace |
| `![what it shows](assets/images/boat.jpg "caption")` | Imagen |
| `[^1]` y, en otro lugar, `[^1]: text` | Nota |

## Bloques

Una cita con su fuente.

```
> The sea was there before us.
>
> — An old skipper
```

Una lista con viñetas, una numerada y una de tareas.

```
- bread
- cheese

1. Cast off.
2. Set sail.

- [ ] to do
- [x] done
```

Una tabla.

```
| Day | Tide |
|---|---|
| Monday | 6.12 |
| Tuesday | 7.01 |
```

Un poema. Termine cada verso con una barra invertida, salvo el último de cada estrofa.

```
<div class="verse">

The boat came in at six,\
and nobody was there.

</div>
```

Una carta.

```
<div class="letter">

Dear Anna,

I will be late.

</div>
```

Una conversación.

```
<div class="conversation">

- **Anna:** Where are you?
- **Bram:** Nearly there.

</div>
```

Un recuadro. Puede sustituir `NOTE` por `TIP`, `IMPORTANT`, `WARNING` o `CAUTION`.

```
> [!NOTE]
> The tide turns at six.
```

Un pasaje en otro idioma.

```
<div lang="fr">

Il était une fois un bateau.

</div>
```

---

[← Resolver problemas](5-safe/4-trouble.md) · [Índice](README.md) · [Usar la línea de comandos →](7-command.md)
