# The Nile Ledger (beta)

A site for exploring 61,249 papyri and ostraca found in Egypt, from the 300s BC to the 900s AD.

Live at https://zinuos.github.io/nile-ledger/

- **Opening**: a paper theatre of the Nile, cut from ancient objects.
- **Voyage** (`voyage/`): eight towns, each with a guessing game drawn from the counts.
- **All the data** (`data/`): the counts, with every figure traceable to its papyri.
- **Workbench** (`workbench/`, experimental): count, plot and model the data in the browser.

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
- The workbench's statistics engine (Pyodide 0.26.4, about 40 MB) comes from cdn.jsdelivr.net, and only after the visitor agrees to load it.

## Data and credits

See [CREDITS.md](CREDITS.md) for every source, and [LICENSE.md](LICENSE.md) for the terms. In short:

- Papyrus data: OIKONOMIA-DB by A. Ainouche (CC BY 3.0), with dates, places, titles and Greek lines from the Heidelberger Gesamtverzeichnis and the Duke Databank of Documentary Papyri via papyri.info (CC BY 3.0).
- Wheat prices in `data/wb/harper.json`: K. Harper, "Database of Prices, Wages, and Rents for Roman Egypt" (CC BY-NC-SA 4.0). Non-commercial use only, share alike.
- Images: museum open-access and public-domain photographs, each credited on the site.

The site is free to use and non-commercial.
