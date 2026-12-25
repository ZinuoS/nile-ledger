# Licences

This site is free to use and non-commercial. Different parts carry different terms.

## Site code and text

Copyright 2026, the author of The Nile Ledger. No open licence has been chosen for the site's own code and text yet; until one is, all rights are reserved.

## Data

| What | Files | Licence |
|---|---|---|
| OIKONOMIA-DB, A. Ainouche: machine-read sums, prices, taxes, people and document kinds | `data/docs.json`, `data/wb/*.json` except `harper.json`, and the figures inside the pages | CC BY 3.0, https://creativecommons.org/licenses/by/3.0/ |
| Heidelberger Gesamtverzeichnis der griechischen Papyrusurkunden Ägyptens (HGV), via papyri.info: dates, find-places, titles, publication names | the same files | CC BY 3.0 |
| Duke Databank of Documentary Papyri (DDbDP), via papyri.info: lines of Greek text | the pages that quote them | CC BY 3.0 |
| K. Harper, "Database of Prices, Wages, and Rents for Roman Egypt from the First through Seventh Centuries CE", DARMC Scholarly Data Series 2016-5 | `data/wb/harper.json` only | CC BY-NC-SA 4.0, https://creativecommons.org/licenses/by-nc-sa/4.0/ |
| Pleiades: coordinates of places | inside the pages and `data/wb/map.json` | CC BY 3.0 |
| Natural Earth: outline of Egypt and the Nile; the coastline behind the map of inscriptions | `data/wb/map.json`, `data/lat_land.json` and inside the pages | public domain |
| LIRE v3.0 (V. Kaše, P. Heřmánková, A. Sobotková; doi:10.5281/zenodo.8431452), built from EDH and EDCS: dates, places and types of Latin inscriptions, no texts | `data/lat.json` | CC BY 4.0 on its Zenodo record |

Corrections made to OIKONOMIA-DB for this site are listed on the site. The source files themselves were not changed.

**Harper's data is NonCommercial and ShareAlike.** It may not be used commercially, and nobody may charge money for access to it. Anything you make that contains it must carry the same licence. Workbench exports that contain Harper's rows say so in their first lines; exports without them are CC BY.

## Images and sounds

Every image is cut from a photograph of an ancient object that its museum or Wikimedia Commons states is CC0, open access or in the public domain. Every sound is a Creative Commons 0 recording. Each is credited in [CREDITS.md](CREDITS.md) and on the site.

## Software in the built files

The JavaScript bundles include React, three.js and @react-three/fiber, each under the MIT licence. Their notices are in [THIRD-PARTY-LICENSES.txt](THIRD-PARTY-LICENSES.txt).

Not in this repository, but loaded by the pages: the typefaces Forum, Alegreya Sans and GFS Didot from Google Fonts (SIL Open Font License), and Pyodide from cdn.jsdelivr.net (Mozilla Public License 2.0) with the Python packages it loads.
