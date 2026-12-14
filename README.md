<div align="center">

<a href="https://ageoffreedom.org"><img src="docs/hero.jpg" alt="Haiti: Age of Freedom — the welcome card over the relief map of the island, with the timeline of eight chapters from 1492 to 1934" width="100%"></a>

# Haiti: Age of Freedom

**The history of Haiti, chapter by chapter, on an interactive map.**

1492 – 1934 · eight chapters · sixteen capsules · every fact sourced<br>
English · Français · Kreyòl ayisyen

### [ageoffreedom.org](https://ageoffreedom.org)

[Read the story](https://ageoffreedom.org) · [Sources and bibliography](https://ageoffreedom.org/sources) · [About the project](https://ageoffreedom.org/about)

</div>

---

Haiti is the only nation born from a successful revolt of enslaved people. *Age of Freedom* tells how it happened, and
what it cost, from the first enslaved Africans brought to the island to the end of the American occupation in 1934.

**This repository is the history itself**: every line a reader sees on [ageoffreedom.org](https://ageoffreedom.org),
in three languages, with the source of each fact and what historians still debate. It is published here so that
anyone can read it closely, check it, correct it and reuse it.

<table>
  <tr>
    <td width="50%"><img src="docs/map.jpg" alt="The map of the island in 1803, with the list of the eight chapters and the 'who rules' card"></td>
    <td width="50%"><img src="docs/chapter.jpg" alt="Chapter V, slide one: the French fleet off Cap-Français in February 1802"></td>
  </tr>
  <tr>
    <td><b>A map that moves through time.</b> Drag the timeline and the island changes hands: who rules, where, and since when.</td>
    <td><b>Stories told slide by slide.</b> Three or four short lines for everyone, a “More” for the figures and the nuance, and the documents of the time one click away.</td>
  </tr>
  <tr>
    <td><img src="docs/capsule.jpg" alt="The capsule 'The Debt of Independence', opening on the royal ordinance of 17 April 1825"></td>
    <td><img src="docs/sources.jpg" alt="The bibliography page"></td>
  </tr>
  <tr>
    <td><b>Capsules.</b> Short standalone stories on one theme: the debt of independence, the people named in the runaway notices, Belley from Gorée to the Convention, the Citadelle, Bolívar in Haiti…</td>
    <td><b>Nothing without a source.</b> Every slide says where it comes from, what historians still debate is said to be debated, and the bibliography is a page of its own.</td>
  </tr>
</table>

## The eight chapters

| | Chapter | Years | File |
|---|---|---|---|
| I | The First Chains | 1492–1697 | [`chapter-1.json`](history/chapter-1.json) |
| II | Sugar and Slavery | 1697–1791 | [`chapter-2.json`](history/chapter-2.json) |
| III | The Night of Fire | 1791–1793 | [`chapter-3.json`](history/chapter-3.json) |
| IV | Toussaint Louverture | 1793–1802 | [`chapter-4.json`](history/chapter-4.json) |
| V | Liberty or Death | 1802–1804 | [`chapter-5.json`](history/chapter-5.json) |
| VI | The First Free Nation | 1804–1825 | [`chapter-6.json`](history/chapter-6.json) |
| VII | The Price of Freedom | 1825–1915 | [`chapter-7.json`](history/chapter-7.json) |
| VIII | The Occupation | 1915–1934 | [`chapter-8.json`](history/chapter-8.json) |

## The sixteen capsules

| Capsule | File |
|---|---|
| Enriquillo | [`capsule-enriquillo.json`](history/capsule-enriquillo.json) |
| Tortuga: buccaneers and freebooters | [`capsule-flibuste.json`](history/capsule-flibuste.json) |
| Mawon: the people in the newspaper | [`capsule-mawon.json`](history/capsule-mawon.json) |
| Saint-Domingue in 1789 | [`capsule-1789.json`](history/capsule-1789.json) |
| Belley: From Gorée to the Convention | [`capsule-belley.json`](history/capsule-belley.json) |
| Five years of the red coats | [`capsule-redcoats.json`](history/capsule-redcoats.json) |
| The Constitution of 1801 | [`capsule-constitution1801.json`](history/capsule-constitution1801.json) |
| The Battle of Vertières | [`capsule-vertieres.json`](history/capsule-vertieres.json) |
| The Citadelle | [`capsule-citadelle.json`](history/capsule-citadelle.json) |
| Vastey: the kingdom writes back | [`capsule-vastey.json`](history/capsule-vastey.json) |
| Bolívar in Haiti | [`capsule-bolivar.json`](history/capsule-bolivar.json) |
| One island, 1822–1844 | [`capsule-oneisland.json`](history/capsule-oneisland.json) |
| The Debt of Independence | [`capsule-debt.json`](history/capsule-debt.json) |
| Firmin: the equality of the human races | [`capsule-firmin.json`](history/capsule-firmin.json) |
| Charlemagne Péralte and the Cacos | [`capsule-peralte.json`](history/capsule-peralte.json) |
| The pen against the occupation | [`capsule-plume.json`](history/capsule-plume.json) |

<div align="center">
<img src="docs/phone-map.jpg" alt="The map on a phone" width="260">&nbsp;&nbsp;&nbsp;<img src="docs/phone-story.jpg" alt="A chapter on a phone" width="260">
</div>

## How to read the files

Everything is in [`history/`](history/), as plain JSON. Any text a reader sees is given three times, as
`{ "en": …, "fr": …, "ht": … }`.

| File | What it holds |
|---|---|
| `campaign.json` | The frame: the eight chapters with their years and teasers, the dates of the long timeline, who ruled which part of the island and when, the place names by period. |
| `chapter-<n>.json` | A chapter. `intro` and `outro` are its slides; some chapters have a `battle` (the day retraced step by step) or `figures` (pages of numbers, each with its source). |
| `capsule-<id>.json` | A capsule: `slides`, and sometimes a `ledger` or `figures`. |
| `heroes.json` | The portrait cards: who they were, what they said, and where the likeness comes from (or that none exists). |
| `archive.json` | The prints, maps, portraits and documents of the time shown on the site, each with its holder, its source and its licence. |
| `library.json`, `listen.json` | The bibliography: books, printed sources of the time, archives, websites, and things to listen to. |
| `datasets/` | The data the stories count from, with the terms of each in its [README](history/datasets/README.md). |

Inside a story:

- A **slide** has a `date`, a `place`, a `title` and its `lines`: the text for everyone. `more` holds the second layer,
  the figures and the nuance.
- `src` lists the sources of that slide; they point to the story's **`sources`**, the full references with their links.
- **`disputed`** is what historians debate: the question (`claim`) and where the evidence stands (`note`).

The rules of the text: every fact has a source; what comes from tradition, or from one late witness, is said to be so
in the sentence itself; figures that historians dispute are given as ranges.

## Corrections

*Age of Freedom* is written from open, publicly available sources, by someone who is not a historian and says so.
AI tools assist with drafting and translation, and the Haitian Creole text still awaits a native reviewer. The
editorial policy is on the [About page](https://ageoffreedom.org/about).

Found a mistake, a wrong date, a clumsy translation, a better source?
[Open an issue](https://github.com/big-bert/ageoffreedom/issues) or propose a change to the file: corrections are
welcome, with a reference.

## Licence

- The **text** in `history/` is under [CC BY-SA 4.0](LICENSE): quote it, reprint it, translate it, adapt it, with
  credit to "Haiti: Age of Freedom, ageoffreedom.org" and under the same licence.
- The **data sets** in `history/datasets/` and the archive items described in `archive.json` keep the licence of
  their source; several allow non-commercial use only.
- **Reserved:** the name, the emblem, the illustrations and the design of the website, and any product for sale that
  carries them. Merchandise is made and sold by MMPB Studio only; it is what pays for the project.

The details are in [LICENSING.md](LICENSING.md).

## Who

Made by **Bertrand Martin** at [MMPB Studio](https://mmpb.studio) in Rome, as part of [haiti.la](https://haiti.la), a
home for Haitian games, history and culture.

<div align="center">

*Liberté ou la mort.*

</div>
