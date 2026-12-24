---
description: All formats JabRef and JabKit can export to
---

# Export formats

JabRef offers these formats at **File → Export**, and JabKit offers them in [`jabkit convert`](../../jabkit.md#converting-between-formats).

The format ID is the value for the `--output-format` option of JabKit.

| Format | Format ID | File extension |
| --- | --- | --- |
| Academic Pages | `academicpages` | `.md` |
| BibO RDF | `bibordf` | `.rdf` |
| BIBFRAME 2.0 RDF/XML | `bibframe` | `.rdf` |
| CFF (Citation File Format) | `cff` | `.cff` |
| CSL YAML | `yaml` | `.yml`, `.yaml` |
| CSV | `csv` | `.csv` |
| DIN 1505 | `din1505` | `.rtf` |
| DocBook 4 | `docbook4` | `.xml` |
| DocBook 5.1 | `docbook5` | `.xml` |
| Embedded BibTeX (`.bib` file embedded in a PDF) | `bib` | `.pdf` |
| Endnote (text) | `endnote` | `.txt` |
| EndNote XML | not selectable in JabKit | `.xml` |
| Harvard RTF | `harvard` | `.rtf` |
| Hayagriva YAML (used by Typst) | `hayagrivayaml` | `.yml`, `.yaml` |
| HTML | `html` | `.html` |
| HTML list | `listrefs` | `.html` |
| HTML table | `tablerefs` | `.html` |
| HTML table (with Abstract & BibTeX) | `tablerefsabsbib` | `.html` |
| ISO 690 | `iso690txt` | `.txt` |
| ISO 690 RTF | `iso690rtf` | `.rtf` |
| Markdown publications | `markdown-publications` | `.md` |
| Markdown titles | `title-md` | `.md` |
| MIS Quarterly | `misq` | `.rtf` |
| MODS | `mods` | `.xml` |
| MS Office 2007 | `MSBib` | `.xml` |
| Old OpenOffice/LibreOffice Calc format | `oocalc` | `.sxc` |
| OpenDocument spreadsheet | `ods` | `.ods` |
| OpenOffice/LibreOffice CSV | `oocsv` | `.csv` |
| Plain XMP | `xmp` | `.xmp` |
| RIS | `ris` | `.ris` |
| Simple HTML | `simplehtml` | `.html` |
| XMP-annotated PDF | `pdf` | `.pdf` |

JabKit additionally supports `bibtex`, which writes a `.bib` file and is the default of `jabkit convert`.

You can add your own formats with [custom export filters](customexports.md).
The command `jabkit convert --help` lists all formats available in your installation.
