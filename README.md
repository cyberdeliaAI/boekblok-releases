<p align="center"><img src="images/hero.png" alt="Boekblok for Mac. From manuscript to ebook. The Classic editor and its e-reader beside an illustrated book."></p>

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
- We check sample EPUBs with EPUBCheck across all twelve book themes.
- We run axe-core on exported pages to catch accessibility problems. A manual review covers questions automated tools cannot answer.
- The app was stopped, and the disk was full, at every step of saving a book. No saved text was lost.
- We use Boekblok to publish all five editions of the [manual](manual/README.md) and check each one with EPUBCheck.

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

If Homebrew asks you to trust the cask, [review it](https://github.com/cyberdeliaAI/homebrew-apps/blob/main/Casks/boekblok.rb) first. To trust just Boekblok, run `brew trust --cask cyberdeliaAI/apps/boekblok` and repeat the installation.

**Updating to 0.3.0** · In 0.2.0, choose **Boekblok → Check for updates…**. If you have 0.1.0, install the new version manually. For Homebrew installations, run `brew upgrade --cask cyberdeliaAI/apps/boekblok`.

## Three rooms, one book

### Write

Your text at the left, the page of the ebook at the right. Notes, tables, letters, verse and pictures, all with the keyboard if you like. If you change the file in another program, the change comes in by itself.

<img src="images/write.png" alt="The chapter list, the text of The Auditor and a small e-reader showing the same chapter.">

### Design

Choose from twelve book themes. New in 0.3.0 are Folio, Cathedral, Salon, Noir, Atlas and Sonnet. Compare chapter openings and scene breaks using your own text. Preview the result on an e-reader, a phone or a tablet, with large letters or on a dark page.

<img src="images/themes.png" alt="The same first page of a chapter in five themes: Harbour, Ribbon, Undertow, Daylight and Workbench.">

<img src="images/design.png" alt="Six chapter openings in the Harbour theme beside a framed e-reader.">

### Publish

Boekblok goes through the book as a reader and a shop would, says what they would stumble over, and takes you to the place. Then it makes an edition for each shop in one go, and [checks every one of them](#checked-four-times-over).

<img src="images/publish.png" alt="The Publish view shows no blockers or warnings and a reminder to review accessibility.">

## The manual

<a href="manual/README.md"><img src="images/manual.jpg" width="190" align="right" alt="The cover of the Boekblok manual."></a>

From your first manuscript to a file in the shop, in the order in which a book comes about.

- **[Read it here](manual/README.md)**, page by page
- Download the EPUB manual in your language.

[English](https://github.com/cyberdeliaAI/boekblok-releases/releases/download/v0.3.0/Boekblok-manual.epub) · [Nederlands](https://github.com/cyberdeliaAI/boekblok-releases/releases/download/v0.3.0/Boekblok-manual-nl.epub) · [Deutsch](https://github.com/cyberdeliaAI/boekblok-releases/releases/download/v0.3.0/Boekblok-manual-de.epub) · [Français](https://github.com/cyberdeliaAI/boekblok-releases/releases/download/v0.3.0/Boekblok-manual-fr.epub) · [Español](https://github.com/cyberdeliaAI/boekblok-releases/releases/download/v0.3.0/Boekblok-manual-es.epub)

In a hurry? *[A book in an afternoon](manual/1-start/2-afternoon.md)* takes you from a manuscript to a finished file.

<br clear="right">

## Good to know

- **Free, and it stays free.** Here, on [boekblok.app](https://boekblok.app/) and, for the Mac, in Homebrew.
- **Your book stays on your computer.** No account is needed. Boekblok checks GitHub for updates at launch and once a day after that. GitHub receives your IP address, the app version, the operating system name and the processor type. You can turn off **Check for updates automatically** in **Settings**.
- **Ebooks only.** No files for print, no PDF. Books in Hebrew, Arabic or another script from right to left are not possible yet.
- **Five languages.** Use the app, help and example book in English, Dutch, German, French or Spanish. The language of your book is a separate choice.
- **It writes nothing for you.** There is no text generator in it.

## Questions

Something goes wrong, or you want to know something? Look first in the [manual](manual/README.md), then [tell it here](../../issues). Everyone can read it there, so leave out passwords, addresses and pages of your manuscript.

## License

Boekblok is free to use, at home and at work, on as many computers as you like. It is not open source: please do not sell it, change it or offer it for download elsewhere. What you write is yours, and so are the ebooks you make. The complete terms are in [License.txt](License.txt).

Boekblok contains parts made by others. [Third-Party Notices.txt](<Third-Party Notices.txt>) names them, with their licenses.
