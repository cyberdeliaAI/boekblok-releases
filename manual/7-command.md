# From the command line

With Boekblok comes a second program without a window, for people who work with scripts. It does the same things in the same way.

- On a Mac it is `/Applications/Boekblok.app/Contents/MacOS/boekblok`.
- On Windows it is `boekblok.exe`, in the folder in which Boekblok is installed.

Make a book, look at what is wrong with it, and export it:

```
boekblok new "The Harbour" --from harbour.docx --author "A. Writer"
boekblok check "The Harbour"
boekblok build "The Harbour" --profile universal --profile kindle --out ebooks
```

| Command | What it does |
|---|---|
| `new` | Makes a book from a Word file, a Markdown file, a folder or a ZIP archive |
| `check` | Lists what is wrong, and with `--epub` also checks a finished file |
| `build` | Makes the ebooks, reads them back and checks them |
| `accept` | Accepts a remark, with a reason |
| `info` | Says what is in a book |
| `diff` | Compares two ebooks by what a reader would notice |
| `exports` | Says what was exported, and what is out of date |
| `pack`, `unpack` | Puts a book in one file, and takes it out again |

Each command explains itself with `--help`. With `--json`, most of them give their answer in a form that another program can read. `build` ends with 0 only when every file was made, compared and checked by EPUBCheck.
