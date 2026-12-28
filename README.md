<p align="center"><img src="images/hero.png" alt="Boekblok · From manuscript to ebook. The editor and e-reader preview on a Mac."></p>

**English** · [Nederlands](README.nl.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Español](README.es.md)

<p align="center"><b><a href="https://github.com/cyberdeliaAI/boekblok-releases/releases/tag/v0.3.0">Download 0.3.0</a></b> &nbsp;·&nbsp; <b><a href="manual/README.md">Read the manual</a></b> &nbsp;·&nbsp; <b><a href="https://github.com/cyberdeliaAI/boekblok-releases/releases/download/v0.3.0/Boekblok-manual.epub">EPUB manual</a></b> &nbsp;·&nbsp; <b><a href="https://boekblok.app/">boekblok.app</a></b></p>

Turn a Word document, Markdown or plain text into an ebook on your Mac. You can also import an EPUB, Kobo EPUB or HTML publication, edit it and publish a new edition.

Open the [Book inspector](manual/2-text/6-ebook.md) to see the proposed chapters before you import. Review individual scene breaks or save a Markdown copy with images. Keep the original and compare the chapters, notes and formatting, especially in books with a complex layout.

**Five languages.** Use Boekblok, its help, the example book and the manual in English, Dutch, German, French or Spanish. You choose the language of your book separately.

## Download

You need macOS 14 or later. Choose *About This Mac* in the Apple menu to check the chip or processor. Open the disk image and drag Boekblok to Applications. Both editions are signed and have passed Apple’s notarization checks.

| Mac | Boekblok 0.3.0 |
|---|---|
| Apple silicon | [Boekblok_0.3.0_mac-arm64.dmg](https://github.com/cyberdeliaAI/boekblok-releases/releases/download/v0.3.0/Boekblok_0.3.0_mac-arm64.dmg) |
| Intel | [Boekblok_0.3.0_mac-x64.dmg](https://github.com/cyberdeliaAI/boekblok-releases/releases/download/v0.3.0/Boekblok_0.3.0_mac-x64.dmg) |

**[Homebrew](https://brew.sh/)**

```sh
brew install --cask cyberdeliaAI/apps/boekblok
```

If Homebrew asks you to trust the cask, [review it](https://github.com/cyberdeliaAI/homebrew-apps/blob/main/Casks/boekblok.rb) first. To trust just Boekblok, run `brew trust --cask cyberdeliaAI/apps/boekblok` and repeat the installation.

**Updating to 0.3.0** · Back up your projects first. In 0.2.0, choose **Boekblok → Check for updates…**. If you have 0.1.0, install the new version manually. For Homebrew installations, run `brew upgrade --cask cyberdeliaAI/apps/boekblok`.

## Three rooms, one book

### Write

Edit your text alongside the reading preview. Add notes, tables, letters, verse and pictures. Copy a Markdown manuscript into your project to edit it in Boekblok. If you link the original instead, it opens read-only in Boekblok. Make changes in your usual editor.

![The chapter list, the text of The Auditor and an e-reader showing the same chapter.](images/write.webp)

### Design

[Try all twelve themes](https://boekblok.app/#themes) or compare them in Boekblok with your own text. Folio, Cathedral, Salon, Noir, Atlas and Sonnet are new in 0.3.0. See how each handles chapter openings and scene breaks on an e-reader, a phone or a tablet.

![Six chapter title layouts in the Harbour theme beside a framed e-reader preview.](images/design.webp)

### Publish

Review your cover, book details and accessibility. Export a general EPUB for Apple Books, Kobo and other stores, a Kindle edition or both. Footnotes stay with their chapters. Endnotes appear at the back. A return link takes the reader back to the text.

![The Publish view shows the details, cover and accessibility review alongside the text and preview.](images/checks.webp)

## Checked, four times over

1. **Your manuscript.** Boekblok flags issues such as missing images, skipped heading levels and notes without a reference as you work.
2. **Store requirements.** It checks file and cover sizes and looks for prices or links to other stores. Each store makes its own decision.
3. **Text comparison.** Boekblok reopens each EPUB and compares the text with your project. Check the formatting and the destinations of links yourself.
4. **EPUBCheck.** The built-in validator runs offline. A file that fails validation cannot replace your previous successful export. If the report says EPUBCheck did not run, check the file before sending it to a store.

**Your ebook is ready** means the text comparison passed and EPUBCheck found no errors. Save the report for each edition and open the book on a real device before publishing.

![The export report shows the results for the general EPUB and the Kindle edition.](images/publish.webp)

<details>
<summary><b>How we test Boekblok</b></summary>

- More than 3,500 automated tests cover the app.
- We check sample EPUBs with EPUBCheck for all twelve themes.
- We run axe-core on exported pages. A review with five questions covers accessibility choices that require human judgment.
- We simulate interruptions and a full disk at each step of saving a book.
- We publish all five editions of the [manual](manual/README.md) with Boekblok and check each one with EPUBCheck.

</details>

## The manual

<a href="manual/README.md"><img src="images/manual.jpg" width="145" align="right" alt="The Boekblok manual"></a>

Already have a manuscript? Start with *[A book in an afternoon](manual/1-start/2-afternoon.md)*.

- **[Read the manual online](manual/README.md)**
- **[Download the manual as an EPUB](https://github.com/cyberdeliaAI/boekblok-releases/releases/download/v0.3.0/Boekblok-manual.epub)**

All five editions as EPUB files

[English](https://github.com/cyberdeliaAI/boekblok-releases/releases/download/v0.3.0/Boekblok-manual.epub) · [Nederlands](https://github.com/cyberdeliaAI/boekblok-releases/releases/download/v0.3.0/Boekblok-manual-nl.epub) · [Deutsch](https://github.com/cyberdeliaAI/boekblok-releases/releases/download/v0.3.0/Boekblok-manual-de.epub) · [Français](https://github.com/cyberdeliaAI/boekblok-releases/releases/download/v0.3.0/Boekblok-manual-fr.epub) · [Español](https://github.com/cyberdeliaAI/boekblok-releases/releases/download/v0.3.0/Boekblok-manual-es.epub)

<br clear="right">

## Good to know

- **Your manuscript stays on your Mac.** You can work offline without an account.
- **Updates.** At launch and once a day after that, Boekblok checks GitHub for updates. GitHub receives your IP address, the app version, the operating system name and the processor type. You can turn off **Check for updates automatically** in **Settings**.
- **Ebooks only.** Boekblok does not produce print files or PDFs. Right-to-left scripts are not supported yet.
- **Your writing is yours.** Boekblok has no text generator.

## Questions

Look in the [manual](manual/README.md) or [ask a question on GitHub](https://github.com/cyberdeliaAI/boekblok-releases/issues). Posts are public. Leave out passwords, personal details and excerpts from your manuscript.

## License

Boekblok is free for personal and business use on as many computers as you like. It is closed source. You may not sell, modify or redistribute it publicly. You own your writing and the ebooks you make. The full terms and third-party licenses are available here. [License.txt](License.txt) · [Third-Party Notices.txt](<Third-Party Notices.txt>)
