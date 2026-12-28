# Utiliser la ligne de commande

[Sommaire](README.md) · [English](../7-command.md) · [Nederlands](../nl/7-command.md) · [Deutsch](../de/7-command.md) · **Français** · [Español](../es/7-command.md)

Boekblok fournit un outil en ligne de commande pour le Terminal et les scripts. Avec une installation standard, son chemin est `/Applications/Boekblok.app/Contents/MacOS/boekblok`.

Cet exemple crée un livre, le vérifie et exporte deux éditions. Créez d’abord le dossier `ebooks`. Si le Terminal ne trouve pas la commande `boekblok`, utilisez son chemin complet.

```
boekblok new "The Harbour" --from harbour.docx --author "A. Writer"
boekblok check "The Harbour"
boekblok build "The Harbour" --profile universal --profile kindle --out ebooks
```

| Commande | Fonction |
|---|---|
| `new` | Crée un livre à partir d’un fichier Word, EPUB ou Markdown, d’un dossier ou d’une archive ZIP. |
| `check` | Liste les problèmes et vérifie aussi un EPUB existant avec `--epub`. |
| `build` | Crée les livres numériques, les relit et les vérifie. |
| `accept` | Accepte un signalement en précisant le motif. |
| `info` | Affiche les informations du livre. |
| `diff` | Compare deux livres du point de vue du lecteur. |
| `exports` | Affiche les exportations précédentes et les éditions à mettre à jour. |
| `pack`, `unpack` | Regroupe le livre dans un fichier ou en extrait le contenu. |

Ajoutez `--help` pour consulter l’aide de chaque commande. La plupart acceptent `--json` pour produire des données lisibles par un programme. `build` ne renvoie le code 0 que si tous les fichiers ont été créés, comparés et vérifiés avec EPUBCheck.

---

[← Markdown en un coup d’œil](6-markdown.md) · [Sommaire](README.md) · [Raccourcis clavier →](8-keys.md)
