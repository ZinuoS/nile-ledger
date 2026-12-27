# The Nile Ledger (v0.1)

A site for exploring 61,249 papyri and ostraca found in Egypt, from the 300s BC to the 1000s AD.

Live at https://zinuos.github.io/nile-ledger/

- **Home**: one question answered with its chart, three more to run, and a paper theatre of the Nile, cut from ancient objects, with three doors.
- **Ask** (`workbench/`): pick a question or type a code, and get a chart and the papyri behind it. Count, plot and model the data in the browser.
- **Browse** (`data/`): every count on one page, by town and century, each traceable to its papyri.
- **Sail** (`voyage/`): a guessing game in eight towns, drawn from the counts.
- **About** (`about/`): who made it, how to cite it, and the credits.

To cite: Shi, Z. (2026). The Nile Ledger, version 0.1. https://zinuos.github.io/nile-ledger/ (see [CITATION.cff](CITATION.cff)).

## The shorthand in Ask the papyri

Type **who, when, what, function** in the command line and press Enter. Any part but the function can be left out, the order is fixed, and capitals do not matter.

    OXY III WOM

means: women and guardians in Oxyrhynchus, AD 200s.

Every line opens into a full command, shown under the line and on the panel. The full command is what gets saved, shared and cited, and it can be edited.

| Part | Codes |
|---|---|
| Who | `OXY` Oxyrhynchus, `KAR` Karanis, `TEB` Tebtynis, `PHIL` Philadelphia, `PTOL` Ptolemais Euergetis, `HERM` Hermopolis, `ELE` Elephantine, `MENA` Abu Mena, `THEB` Thebes (a district), `ARS` Arsinoite district, `EG` all Egypt (the default) |
| When | Roman numerals for centuries: `III` is AD 200s, `IIBC` is the 100s BC, `III-V` is a range. Also `200s`, and `PTO`, `ROM`, `LATE` for the Ptolemaic, Roman and late antique periods |
| What | `REC` receipts, `CON` contracts, `LET` private letters, `PET` petitions, `LOAN`, `SALE`, `LEASE`. The goods `WHEAT`, `WINE`, `OIL`, `BARLEY` work with `PRC` only |

### The ten functions

| Code | Shows |
|---|---|
| `DES` | A profile: how many papyri, when, what kinds, the biggest source, how much is dated and placed |
| `TIME` | Count by century |
| `MIX` | Kinds of text, as shares |
| `GOLD` | Silver and gold by century, as shares, by sums and by papyri side by side |
| `WOM` | Women with and without a guardian |
| `PRC` | Prices, machine-read beside Harper's |
| `MAP` | Papyri on the map |
| `VS` | Two places side by side: `OXY VS KAR MIX` |
| `TXT` | One papyrus: `TM21734 TXT` or `P.Oxy. 8 1112 TXT` |
| `LIST` | The papyri behind the panel in front, sortable, with CSV |

A line with no function gives the profile.

### Flags, after the function

| Flag | Does |
|---|---|
| `/1V` | One papyrus, one vote, so a long text counts once |
| `/EX TM86376` | Leaves a text out |
| `/N` | Counts, not shares |
| `/25` | 25-year bins |

### Latin inscriptions

A line that starts with `LAT` asks a second collection: 182,851 Latin inscriptions from LIRE v3.0, a lab. The order is the same: `LAT BRIT II MIX` is the types of inscription in Britannia, AD 100s. `LAT` alone lists its codes. `DES`, `TIME`, `MIX`, `MAP`, `VS`, `LIST` and `TXT` work; prices, gold, guardians, models and exports are for the papyri only. `TIME` shares each inscription over the centuries its date range touches; `/MID` counts it whole, in the century of the middle of its range.

### Working like a terminal

- `> WOM` runs a function on the last selection.
- `SAVE name` keeps a selection and `@name WOM` uses it. It lives only in your browser; "Save workspace" puts it in the file too.
- Up and down arrows walk through past lines. F1 opens the cheat sheet. `HELP` lists the full commands.
- Clicking a papyrus opens its card. "cite this" on a panel gives the shorthand, the full command, the data version, the date and a link.
- A link can carry a line: `workbench/?q=OXY%20III%20WOM`.

### The lesson

A two-minute lesson inside Ask the papyri answers one question, "Did women in Oxyrhynchus start acting without a guardian?", in six steps: `OXY DES`, `OXY III DES`, `OXY III WOM`, a click on a bar and then on a papyrus, `OXY III WOM /1V`, and "cite this". It is offered once on a first visit and then lives behind the "Lesson" button. It can be skipped at any step, and it puts back whatever was open before it started. Whether it was finished is remembered in your browser only.

## Read this first

- A program read the Greek. **No papyrologist has checked the extraction.** Every figure is unverified.
- More papyri from a place means more survived there, not that the place was richer or busier.
- Every result is an association among surviving texts, not a rate in ancient Egypt.
- Silver and gold sums are separate money systems and are never added or compared.
- "Found at" is where a papyrus was dug up or bought, not always where it was written.

Found a mistake? Please open an issue: https://github.com/ZinuoS/nile-ledger/issues

## What is in this repository

This repository holds the built site only: static HTML, CSS, JavaScript, images, sounds and data files. Nothing runs on a server.

Two things are fetched from other hosts when a page is open:

- The typefaces (Forum, Alegreya Sans, GFS Didot) come from Google Fonts.
- The statistics engine of Ask the papyri (Pyodide 0.26.4, about 40 MB) comes from cdn.jsdelivr.net, and only after the visitor agrees to load it.

## Data and credits

See [CREDITS.md](CREDITS.md) for every source, and [LICENSE.md](LICENSE.md) for the terms. In short:

- Papyrus data: OIKONOMIA-DB by A. Ainouche (CC BY 3.0), with dates, places, titles and Greek lines from the Heidelberger Gesamtverzeichnis and the Duke Databank of Documentary Papyri via papyri.info (CC BY 3.0).
- Latin inscriptions in `data/lat.json`: LIRE v3.0 by V. Kaše, P. Heřmánková and A. Sobotková (CC BY 4.0 on its Zenodo record), built from EDH (CC BY-SA 4.0) and EDCS (its site claims copyright and names no licence). No texts.
- Wheat prices in `data/wb/harper.json` and in `data/wb/pack/harper.json`, the same table as Ask fetches it: K. Harper, "Database of Prices, Wages, and Rents for Roman Egypt" (CC BY-NC-SA 4.0). Non-commercial use only, share alike.
- Images: museum open-access and public-domain photographs, each credited on the site.

The site is free to use and non-commercial.
