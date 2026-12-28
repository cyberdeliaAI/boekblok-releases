# Arbeiten mit der Befehlszeile

[Inhalt](README.md) · [English](../7-command.md) · [Nederlands](../nl/7-command.md) · **Deutsch** · [Français](../fr/7-command.md) · [Español](../es/7-command.md)

Zum Lieferumfang gehört ein Befehlszeilenprogramm für das Terminal und für Skripte. Bei einer Standardinstallation finden Sie es unter `/Applications/Boekblok.app/Contents/MacOS/boekblok`.

Das Beispiel erstellt ein Buch, prüft es und exportiert zwei Ausgaben. Legen Sie zuerst den Ordner `ebooks` an. Wenn der Befehl `boekblok` nicht im Suchpfad steht, verwenden Sie den vollständigen Pfad.

```
boekblok new "The Harbour" --from harbour.docx --author "A. Writer"
boekblok check "The Harbour"
boekblok build "The Harbour" --profile universal --profile kindle --out ebooks
```

| Befehl | Funktion |
|---|---|
| `new` | Erstellt ein Buch aus Word, EPUB, Markdown, einem Ordner oder einem ZIP-Archiv. |
| `check` | Listet Probleme auf. Mit `--epub` prüft es auch ein fertiges E-Book. |
| `build` | Erstellt die E-Books, liest sie erneut ein und prüft sie. |
| `accept` | Akzeptiert eine Meldung mit Begründung. |
| `info` | Zeigt Informationen zum Buch an. |
| `diff` | Vergleicht zwei E-Books aus Lesersicht. |
| `exports` | Zeigt frühere Exporte und veraltete Ausgaben. |
| `pack`, `unpack` | Packt ein Buch in eine Datei oder entpackt es. |

`--help` erläutert den jeweiligen Befehl. Die meisten Befehle liefern mit `--json` maschinenlesbare Daten. `build` liefert nur dann den Status 0, wenn alle Dateien erstellt, verglichen und mit EPUBCheck geprüft wurden.

---

[← Markdown auf einen Blick](6-markdown.md) · [Inhalt](README.md) · [Tastaturkurzbefehle →](8-keys.md)
