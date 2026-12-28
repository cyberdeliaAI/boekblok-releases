# Préparer un texte Markdown

[Sommaire](../README.md) · [English](../../2-text/2-markdown.md) · [Nederlands](../../nl/2-text/2-markdown.md) · [Deutsch](../../de/2-text/2-markdown.md) · **Français** · [Español](../../es/2-text/2-markdown.md)

Markdown est du texte brut enrichi de quelques signes. Un `#` en début de ligne marque un titre et des astérisques indiquent l’italique. Vous pouvez écrire dans Obsidian, iA Writer, Kladje ou tout autre éditeur de texte. Un aide-mémoire figure à la fin de ce manuel.

## Fichier, dossier ou archive ZIP

Dans un fichier unique, chaque titre de niveau `#` ouvre un chapitre. Si vous utilisez `#` pour les parties et `##` pour les chapitres, ou si le premier titre est celui du livre, précisez-le dans **Niveaux de titres**.

Dans un dossier, chaque fichier devient un chapitre et chaque sous-dossier une partie. Boekblok classe les noms en plaçant 2 avant 10. Pour imposer un ordre, créez un fichier `book.md` contenant uniquement une liste de liens vers les chapitres dans l’ordre souhaité. Vous pouvez aussi importer le dossier sous forme d’archive ZIP.

Les fichiers comme `README.md` et les dossiers de notes sont décochés par défaut. Cochez-les s’ils font partie du livre.

## Copier ou lier les fichiers

- **Copier les fichiers dans le livre** — modifiez la copie dans Boekblok ou dans le dossier du livre avec votre éditeur.
- **Utiliser les fichiers à leur emplacement actuel** — continuez à écrire dans votre éditeur. À chaque enregistrement, Boekblok actualise le texte et l’aperçu. Les fichiers liés sont en lecture seule dans Boekblok.

En cas de doute, choisissez la copie. Vous pourrez intégrer les fichiers liés plus tard avec **Regrouper les fichiers dans le livre…**.

## Obsidian et Pandoc

Boekblok reconnaît les liens Obsidian comme `[[note]]`, les commentaires entre `%%` et les extensions de Pandoc. Vérifiez la variante détectée dans **Markdown**.

---

[← Préparer un manuscrit Word](1-word.md) · [Sommaire](../README.md) · [Écrire →](3-writing.md)
