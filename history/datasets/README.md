# Data

`nyt-haiti-double-debt.csv` is the historical data set of Haiti's payments on the 1825 indemnity and the 1825 loan
("double debt"), 1825–1888, published by The New York Times at https://github.com/nytimes/haiti-debt (copied unchanged,
December 2026). It is used here for non-commercial, educational purposes under the terms in
`nyt-haiti-double-debt.LICENSE`, with credit to The New York Times wherever it is displayed. The GDP column is
Simon Henochsberg's estimate (2016) and the exchange rates are Victor Bulmer-Thomas's, both reprinted by the Times
with permission. How the Times built each column is explained in its README.

The capsule "The Debt of Independence" (`../capsule-debt.json`) reads this file directly: replace it with a newer
release from the same repository and the ledger follows.

`slavevoyages-saint-domingue.csv` lists the 2,336 documented slaving voyages that landed their captives in Saint-Domingue
(1679–1820), taken from the Trans-Atlantic Slave Trade Database of SlaveVoyages (https://www.slavevoyages.org), expanded
data set, 2020 release. One row per voyage: the database's voyage number, ship, year of arrival, flag, port of departure,
owner, captain, place and region of purchase in Africa, port of landing, people embarked and landed, the count recorded on
arrival where one survives, days at sea, and any recorded resistance. Place and region names are the database's own.
`atlantic-saint-domingue.json` holds the counts drawn by the Atlantic pages of chapter II (by year, port, coast and port of
arrival), with the positions of the places. Both are built by `python3 scripts/campaign/atlantic.py` from the download kept
in the research folder `data/campaign/slavevoyages-src/` (git-ignored), which also bakes the coastlines of the map
(`src/app/campaign/atlantic.geo.json`, from Natural Earth, public domain).
Terms: SlaveVoyages states that data drawn from historical documents is in the public domain, and that its imputed data
(here `embarked` and `landed` wherever no count was recorded) is under the Creative Commons Attribution-NonCommercial 3.0
United States licence; commercial use needs the Consortium's written permission. It is used here for non-commercial,
educational purposes, with credit wherever it is shown. Cite as: The Trans-Atlantic Slave Trade Database. 2020.
SlaveVoyages. https://www.slavevoyages.org (accessed December 10, 2026).

The capsule "Saint-Domingue in 1789" (`../capsule-1789.json`) carries its figures in its own file, each with its source.
Its shares of French trade are sums made from the TOFLIT18 data set of French trade statistics
(https://toflit18.medialab.sciences-po.fr, Open Database License 1.0; "Objet général" of 1788, Archives nationales F12 1835):
imports from Saint-Domingue 170.1 million livres tournois out of 516.2 million, exports to it 56.0 out of 465.2 million.
The data set itself is not copied here.

`marronnage-saint-domingue.csv` lists the 12,861 people named in the runaway notices of Saint-Domingue's newspapers
(Les Affiches américaines and its sister papers), 1766–1791: one row per person, with the name the notice gives, an alias,
man/woman/boy/girl, the origin the notice states, the date of the issue, the town of the paper, the parish left, whether the
person left alone or with others, how many weeks they had been gone, and the full French text of the notice. It is derived
from Crystal Nicole Eddins, "Marronnage in Colonial Haiti, 1766–1791", Journal of Slavery and Data Preservation 4:3 (2023),
Harvard Dataverse, https://doi.org/10.7910/DVN/R7YSRB, whose notice texts are the transcriptions of the Université de
Sherbrooke project Le marronnage dans le monde atlantique (Jean-Pierre Le Glaunec and Léon Robichaud,
http://www.marronnage.info, CC BY-NC 2.5 Canada). Eddins's data set is under CC BY-NC-SA 4.0: this derived file is shared
under the same licence, for non-commercial, educational use, with credit to both wherever it is shown.
What was changed: her columns are numeric codes and the documentation gives no key, so `python3 scripts/campaign/marronnage.py`
spells out only the codes that the notices themselves confirm (it prints the check on every run) and leaves the others as
"other"; dates are put in ISO form; in a notice for several people the text and each person's own name are copied to every
row; nine rows without a usable date are dropped. `marronnage-counts.json` holds the counts shown in the capsule's pages of
figures and quoted in its slides: after rebuilding, run the capsule text against it. The download is kept in the research
folder `data/campaign/marronnage-src/` (git-ignored).
The capsule "Mawon: the people in the newspaper" (`../capsule-mawon.json`) reads it: the site serves the list of people as
`/data/notices.json` and the texts year by year as `/data/notices/<year>.json` (see `src/lib/campaign.ts`).

`indemnity-register.csv` is a sample of the government's register of the indemnity, the *État détaillé des liquidations
opérées … par la commission chargée de répartir l'indemnité attribuée aux anciens colons de Saint-Domingue* (Paris,
Imprimerie royale, 1828–1834; public domain), read from the page images on the Digital Library of the Caribbean
(https://www.dloc.com/AA00048002, volumes 00001–00006). Each row is one award (a "payment state" sent to the Caisse des
dépôts et consignations) with its claimants, former owners, property, parish, dates, amount in francs, and the printed
edition and pages; `scan` is the spread in `public/campaign/archive/`, so every line can be checked against print.
It covers 68 awards from nine spreads (about 2.5 million of the 148.8 million francs awarded): the OCR of the scans is too
poor to read the whole register automatically. The complete register is searchable in the CNRS database "Esclavage et
indemnités" (REPAIRS, https://esclavage-indemnites.fr), whose data may not be reused without the CNRS's permission.
It is built by `python3 scripts/campaign/register.py` from the research folder `data/campaign/register-src/` (hand
transcription and page images, git-ignored). Add rows there, re-run, and the "Who was paid" window follows.
