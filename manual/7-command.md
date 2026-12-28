# From the command line

[Contents](README.md) · **English** · [Nederlands](nl/7-command.md) · [Deutsch](de/7-command.md) · [Français](fr/7-command.md) · [Español](es/7-command.md)

Boekblok includes a command-line tool for use in Terminal and in scripts.

You can find it at `/Applications/Boekblok.app/Contents/MacOS/boekblok`.

The example below creates a book, checks it and exports two editions. Create the `ebooks` folder first. If Terminal cannot find `boekblok`, use the full path above.

```
boekblok new "The Harbour" --from harbour.docx --author "A. Writer"
boekblok check "The Harbour"
boekblok build "The Harbour" --profile universal --profile kindle --out ebooks
```

| Command | What it does |
|---|---|
| `new` | Makes a book from a Word file, an EPUB, a Markdown file, a folder or a ZIP archive |
| `check` | Lists what is wrong, and with `--epub` also checks a finished file |
| `build` | Makes the ebooks, reads them back and checks them |
| `accept` | Accepts an issue, with a reason |
| `info` | Says what is in a book |
| `diff` | Compares two ebooks by what a reader would notice |
| `exports` | Says what was exported, and what is out of date |
| `pack`, `unpack` | Puts a book in one file, and takes it out again |

Each command explains itself with `--help`. With `--json`, most of them give their answer in a form that another program can read. `build` ends with 0 only when every file was made, compared and checked by EPUBCheck.

---

[← Markdown at a glance](6-markdown.md) · [Contents](README.md) · [Keyboard shortcuts →](8-keys.md)
