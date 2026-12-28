<p align="center"><img src="images/hero.png" alt="Boekblok: from your manuscript to a beautiful, checked ebook. Beside the name lie three pages of an ebook, each in another theme."></p>

<p align="center">
<b><a href="../../releases">Download</a></b> &nbsp;·&nbsp;
<b><a href="manual/README.md">Read the manual</a></b> &nbsp;·&nbsp;
<b><a href="#checked-four-times-over">How your book is checked</a></b> &nbsp;·&nbsp;
<a href="README.nl.md">Nederlands</a>
</p>

Turn a Word document, Markdown or plain text into an ebook. You can also import an existing EPUB, Kobo EPUB or HTML publication, edit it and publish a new edition.

The [book inspector](manual/2-text/6-ebook.md) shows the suggested chapters before import. Review individual scene breaks, compare the text with the reading preview or save a Markdown copy with images. Keep the original and check the notes, chapters and formatting in complex books.

## Checked, four times over

A beautiful ebook that a shop sends back is no use to anyone. So Boekblok checks your book while you work, and each file once more before you get it.

<img src="images/checks-en.png" alt="Four checks. 1: your text, more than 40 checks. 2: the shops, more than 25 requirements. 3: every word compared with your book. 4: EPUBCheck, no errors, or the file is not saved.">

1. **Your text, while you write.** A picture that is gone, a note without its mark, a heading that skips a level, a typed chapter number too many, quotation marks that do not pair, an ISBN with a wrong digit. *Show* takes you to the place, and often one button puts it right.
2. **The rules of the shops.** The finished file is held against what Amazon, Apple Books, Google Play, Kobo and distributors ask: the size of the cover, of the pictures and of the file, links to another shop, a price in the text.
3. **Every word.** Boekblok opens the ebook that it has just made and compares it with your book, word for word. If something is missing, it says so and gives you no file.
4. **EPUBCheck.** The public checker by which shops judge a file is built in, and runs at every export, also without internet. If it finds an error, the file is not saved, and your last good one stays where it was.

You see the outcome for each file: **EPUBCheck: no errors**, **Text complete**. All of it is in a report that you can keep. For people who listen to a book or read it large there is one more test, of the pages, and a review with five questions that only a person can answer.

<details>
<summary><b>And how Boekblok itself is tested</b></summary>
<br>

- More than 3,500 automatic tests.
- Our test books go through EPUBCheck in all eight editions and all six themes. It finds nothing.
- 2,578 pages of 76 ebooks were tested for accessibility with axe-core. It finds nothing. Such a program sees only part of the problems, which is why the review is there.
- The app was stopped, and the disk was full, at every step of saving a book. No saved text was lost.
- The [manual](manual/README.md) is a book of Boekblok itself: 0 errors and 0 warnings.

What a program cannot promise: a shop always decides for itself, and only you see whether a page is as you want it. So look through your book once before you upload it.

</details>

## Download

Boekblok is available for macOS only.

| Your computer | File |
|---|---|
| **Mac with Apple silicon** (M1 and later) | `Boekblok_…_mac-arm64.dmg` |
| **Mac with an Intel processor** | `Boekblok_…_mac-x64.dmg` |

All files are under **[Releases](../../releases)**. A Mac needs macOS 14 or later. If you do not know which Mac you have, choose *About This Mac* in the Apple menu.

**On a Mac**, open the disk image and drag Boekblok to the folder Applications. The files for the Mac are signed, and Apple has checked them for malicious software.

With [Homebrew](https://brew.sh/) on a Mac:

```sh
brew install --cask cyberdeliaAI/apps/boekblok
```

**Moving from 0.1.0 to 0.2.0** · Install this release manually once. With Homebrew, run `brew upgrade --cask cyberdeliaAI/apps/boekblok`. From 0.2.0, use **Check for updates…** in the **Boekblok** menu. You choose when to install.

## Three rooms, one book

### Write

Your text at the left, the page of the ebook at the right. Notes, tables, letters, verse and pictures, all with the keyboard if you like. If you change the file in another program, the change comes in by itself.

<img src="images/write.png" alt="The room Write: the list of chapters, the text of a chapter, and beside it the same text as a page of the ebook.">

### Design

Six themes with their own chapter openings, ornaments and typography. Choose one, then change what you want. The preview shows your own text, on an e-reader, a phone or a tablet, with large letters and on a dark page too.

<img src="images/themes.png" alt="The same first page of a chapter in five themes: Harbour, Ribbon, Undertow, Daylight and Workbench.">

<img src="images/design.png" alt="The room Design: ways to set the title of a chapter, each drawn with the text of the book, and a page of the ebook.">

### Publish

Boekblok goes through the book as a reader and a shop would, says what they would stumble over, and takes you to the place. Then it makes an edition for each shop in one go, and [checks every one of them](#checked-four-times-over).

<img src="images/publish.png" width="680" alt="The sheet after an export: two ebooks, each with the lines EPUBCheck: no errors, and Text complete.">

## The manual

<a href="manual/README.md"><img src="images/manual.jpg" width="190" align="right" alt="The cover of the Boekblok manual."></a>

From your first manuscript to a file in the shop, in the order in which a book comes about.

- **[Read it here](manual/README.md)**, page by page
- Or as an ebook for your e-reader: `Boekblok-manual.epub`, under [Releases](../../releases). It is a book of Boekblok itself.

In a hurry? *[A book in an afternoon](manual/1-start/2-afternoon.md)* takes you from a manuscript to a finished file.

<br clear="right">

## Good to know

- **Free, and it stays free.** Here, on [boekblok.app](https://boekblok.app/) and, for the Mac, in Homebrew.
- **Your book stays on your computer.** No account is needed. Boekblok checks GitHub for updates at launch and once a day after that. GitHub receives your IP address, the app version and the processor type. Turn off automatic checks in **Settings → Look for new versions**.
- **Ebooks only.** No files for print, no PDF. Books in Hebrew, Arabic or another script from right to left are not possible yet.
- **English and Dutch.** The app speaks both.
- **It writes nothing for you.** There is no text generator in it.

## Questions

Something goes wrong, or you want to know something? Look first in the [manual](manual/README.md), then [tell it here](../../issues). Everyone can read it there, so leave out passwords, addresses and pages of your manuscript.

## License

Boekblok is free to use, at home and at work, on as many computers as you like. It is not open source: please do not sell it, change it or offer it for download elsewhere. What you write is yours, and so are the ebooks you make. The complete terms are in [License.txt](License.txt).

Boekblok contains parts made by others. [Third-Party Notices.txt](<Third-Party Notices.txt>) names them, with their licenses.
