# Preparing Markdown

[Contents](../README.md) · **English** · [Nederlands](../nl/2-text/2-markdown.md) · [Deutsch](../de/2-text/2-markdown.md) · [Français](../fr/2-text/2-markdown.md) · [Español](../es/2-text/2-markdown.md)

Markdown is plain text with a few signs. A line that starts with `#` is a title, words between asterisks are in italics. If you write in Obsidian, iA Writer, Kladje or any editor for plain text, you probably use it already. *Markdown at a glance*, at the back of this manual, has the signs that Boekblok knows.

## One file, or a folder

*One file* is cut at its headings: each `#` starts a chapter. If you use `#` for parts and `##` for chapters, or `#` once for the title of the book, say so under **Heading levels**.

*A folder* with several files becomes one book. Each file is a chapter, and each folder within it a part. Boekblok takes the files in the order of their names, and counts as people do: 2 comes before 10. If you want another order, put a file called `book.md` in the folder with nothing but a list of links to the chapters, in the order that you want.

*A ZIP archive* with such a folder works as well.

Files such as `README.md` or a folder with notes are listed, but not ticked. Tick them if they do belong to the book.

## Copy or follow

For Markdown you choose what the book does with your files:

- **Copy them into the book.** The book has its own text. You go on writing in Boekblok, or in any editor in the folder of the book.
- **Use the files where they are.** You go on writing in your own program, and the book follows. Every time you save there, the text and the preview change here. In Boekblok, linked files are read-only. Edit them in your own program and save the changes there.

If you do not know which, copy. You can always change from following to copying later, with **Collect files into the book…**.

## Obsidian and Pandoc

Boekblok also reads the additions of two other programs: links such as `[[another note]]` and comments between `%%` from Obsidian, and the signs that Pandoc adds. It sees by itself which kind your text is, and shows it under **Markdown**. Change it there if it is wrong.

---

[← Preparing a Word manuscript](1-word.md) · [Contents](../README.md) · [Writing →](3-writing.md)
